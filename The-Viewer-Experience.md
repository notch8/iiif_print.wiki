# IiifPrint: IIIF viewer with indexed child pages (without PDF splitting)

The PDF-splitting pipeline and the "indexed child pages render in the IIIF viewer with their own metadata" behavior are **two independent stacks** in this gem. The splitter is just the default *producer* of the child works the viewer code consumes. If you produce those child works some other way (manual ingest, Bulkrax, your own job), the viewer/manifest stack works the same.

Scope: **Valkyrie path only** (non-ActiveFedora).

## Mental model

- **Splitting** = how child works *get created*. PDF in → N child works out. Lives in `IiifPrint::SplitPdfs::*`, `IiifPrint::Listener`, `IiifPrint::Jobs::ChildWorksFromPdfJob`. **Entirely optional.**
- **Manifest + per-page metadata** = how an existing parent-with-child-works *renders in the viewer*. Lives in the indexer decorators, `LineageService`, `IiifManifestPresenter::Factory` decorator, `ManifestBuilderService` decorator, and `IiifPrint::Metadata`. **This is what you want, and it stands alone as long as the lineage fields are indexed on every work in the graph.**

## 1. The shape of the work graph the manifest expects

The manifest builder assumes a **parent work whose `member_ids` may contain child works (not only FileSets)**, and each child work has its own FileSets:

- Parent work → ordered members: a mix of FileSets and child works.
- Child work → has its own FileSets (the image), plus `is_child = true`.
- Hyrax's `find_parent_work` / `find_child_works` custom queries must work — they're called in `lib/iiif_print/persistence_layer/valkyrie_adapter.rb`. Those are built into Hyrax-on-Valkyrie, so no extra plumbing.

No PDF splitter is required to produce this shape; anything that ends up with child works as members of the parent will work.

## 2. Indexing: the Solr fields the manifest depends on

The child-work indexer decorator (`app/indexers/concerns/iiif_print/child_work_indexer_decorator.rb`) is prepended to `Hyrax::ValkyrieWorkIndexer` and any per-work `…ResourceIndexer`. It writes:

| Field | Source | Purpose |
| --- | --- | --- |
| `descendent_member_ids_ssim` | `LineageService.descendent_member_ids_for` — recursively walks `member_ids` through child works | The field that lets the manifest factory and work-show presenter find every canvas-able FileSet, including those nested under children. |
| `is_page_of_ssim` | `LineageService.ancestor_ids_for` — walks up through parents | Inverse of the above. Required for IIIF content search to walk from a child-page hit back to the parent. Not strictly required to render the manifest, but required for OCR search. |
| `is_child_bsi` | `is_child` model property | Keeps child works out of catalog results; controls the `include_child_works=true` link suffix; signals the parent/child distinction in the UI. |

The FileSet indexer decorator (`app/indexers/concerns/iiif_print/file_set_indexer_decorator.rb`) adds, on FileSets:

- `is_page_of_ssim` — for IIIF content search.
- `all_text_tsimv` / `all_text_timv` — for full-text and highlight matching.
- `digest_ssim` — used by the external-IIIF-URL path.

## 3. The `is_child` model property

Every work that can be a child needs an `is_child` flag.

- **Hyrax flexible (m3) mode**: the host app's profile carries it (or you skip it). `decorate_form_with_adapter_logic` is a no-op under flex.
- **Hyrax simple-schema mode**: the gem ships `config/metadata/child_works_from_pdf_splitting.yaml` and mixes it in via `Hyrax::Schema(:child_works_from_pdf_splitting)` from `ValkyrieAdapter.decorate_with_adapter_logic`.

`split_from_pdf_id` is in the same YAML but is dead weight when nothing is splitting; the indexer reads it conditionally, so an absent value is harmless.

The Valkyrie path does **not** use `IiifPrint::SetChildFlag` (that concern is ActiveFedora-only — it declares RDF predicate properties). To propagate the flag on the Valkyrie path, set `is_child = true` on the child works at create time. The default `IiifPrint.config.child_work_attributes_function` already does this; your custom ingest path needs to do the same.

## 4. The manifest-build code path

Three decorators do the actual work, given the indexed fields above:

1. **`Hyrax::IiifManifestPresenter::Factory#build`** — `app/presenters/iiif_print/iiif_manifest_presenter_factory_decorator.rb`. For a work-type document, reads `descendent_member_ids_ssim` (falling back to `member_ids_ssim`) and builds FileSet presenters for **every nested FileSet**, not just the parent's direct members. This is what makes child pages appear as canvases.
2. **`Hyrax::ManifestBuilderService#manifest_for`** — `app/services/iiif_print/manifest_builder_service_decorator.rb`. After the IIIFManifest gem builds the hash, `sanitize_v2` / `sanitize_v3` walks every canvas, finds the FileSet id from `@id`/`id`, looks up which child work owns it by scanning `descendent_member_ids_ssim` / `member_ids_ssim` on the child-work Solr hits, and attaches per-canvas metadata via `IiifPrint.manifest_metadata_from(work: image, presenter: presenter)`.
3. **`Hyrax::WorkShowPresenter#iiif_viewer?`** — `app/presenters/iiif_print/work_show_presenter_decorator.rb`. Uses the same `descendent_member_ids_ssim` lookup so the viewer is shown when the *children* have viewable images, even if the parent has none.

Per-canvas metadata is shaped by `IiifPrint::Metadata` (`lib/iiif_print/metadata.rb`) using the field list from `IiifPrint.config.metadata_fields` (or AllinsonFlex fields when present), against the child work's Solr document.

## 5. Wiring: `IiifPrint.model_configuration`

Every work type that can act as a parent or a child needs:

```ruby
include IiifPrint.model_configuration
```

What that does on the Valkyrie path (see `lib/iiif_print.rb`):

- Calls `ValkyrieAdapter.decorate_with_adapter_logic` — mixes in the child-works schema and indexer modules.
- Calls `ValkyrieAdapter.decorate_form_with_adapter_logic` — mixes in the form (no-op under flexible mode).
- Sets `iiif_print_lineage_service` on the indexer.

The `pdf_split_child_model` / `pdf_splitter_service` / `pdf_splitter_job` keys are read **only** when a PDF-split is triggered. You can omit them or leave the defaults; nothing fires them unless `IiifPrint::Listener` is subscribed and a PDF FileSet is characterized on a work whose config has those keys.

## 6. Minimum setup checklist (no splitting)

1. **Model**: `include IiifPrint.model_configuration` on every work type that can be a parent or a child. Defaults are fine.
2. **Ingest path** produces:
   - the parent work, with child works as ordered members
   - each child work with `is_child = true` and its own FileSets attached
3. **Indexer**: the decorator auto-prepends to `Hyrax::ValkyrieWorkIndexer` and per-resource indexers. Reindex parents and children so `descendent_member_ids_ssim`, `is_page_of_ssim`, and `is_child_bsi` are populated.
4. **FileSet indexer**: decorator runs automatically; populates `is_page_of_ssim`, `all_text_*`, `digest_ssim`.
5. **SolrDocument**: `app/models/concerns/iiif_print/solr_document_decorator.rb` is mixed in automatically, giving `#file_set_ids` (descendent-aware) and `is_child` attribute access.
6. **App initializer** (`config/initializers/iiif_print.rb`): only the manifest/metadata config you actually want — `default_iiif_manifest_version`, `metadata_fields`, optional `sort_iiif_manifest_canvases_by`, `iiif_metadata_field_presentation_order`. Do not set splitting-specific config.
7. **Don't let the splitting listener fire incidentally.** The engine subscribes `IiifPrint::Listener` unconditionally. On the Valkyrie path the listener only acts on PDF FileSet characterization for a parent work whose `iiif_print_config` has a splitter job. To make sure nothing splits, either:
   - skip `model_configuration` and wire the indexer/manifest decorators by hand, **or**
```
class NoOpSplitter
  def self.never_split_pdfs?
    true
  end
end

class Book < Hyrax::Work
  include IiifPrint.model_configuration(
    pdf_split_child_model: Page,         # left in for some reason
    pdf_splitter_service: NoOpSplitter
  )
end
```
   - keep `model_configuration` and override `pdf_splitter_job` with a no-op (smaller diff):
```
class Book < Hyrax::Work
  include IiifPrint.model_configuration
  # no pdf_split_child_model: ... → splitting is off for Book
end
```
