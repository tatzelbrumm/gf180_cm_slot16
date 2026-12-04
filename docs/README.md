# Slot 16 documentation: preview

**Status: preview, 4 Dec 2026, before the design review. Not final.** No silicon exists; every number is from
simulation or a layout check.

| File | What |
| --- | --- |
| [`chipalooza3_as_delivered/pdf/slot16_digest_2page.pdf`](chipalooza3_as_delivered/pdf/slot16_digest_2page.pdf) | 2-page summary |
| [`chipalooza3_as_delivered/pdf/slot16_digest_3page.pdf`](chipalooza3_as_delivered/pdf/slot16_digest_3page.pdf) | 3-page data sheet digest |
| [`chipalooza3_as_delivered/pdf/slot16_digest_5page.pdf`](chipalooza3_as_delivered/pdf/slot16_digest_5page.pdf) | 5-page data sheet digest |
| [`chipalooza3_as_delivered/pdf/slot16_datasheet.pdf`](chipalooza3_as_delivered/pdf/slot16_datasheet.pdf) | full data sheet, 15 pages |
| [`chipalooza3_as_delivered/pdf/slot16_databook.pdf`](chipalooza3_as_delivered/pdf/slot16_databook.pdf) | data book, 81 pages |

- **Describes:** the delivered package on `main` of this repository (`final/gds/slot_16.gds`, md5 `05e0f3ab…`, and
  `pads/`). This branch adds only `docs/`; the package files are those of `main` @ `25f1f51`.
- **Source:** `tatzelbrumm/gf180_cm_ip__single2diff2single`, branch `claude/d-docs` @ `1d80ccf6` (merged into `migration`). The PDFs were built
  there from `d99e4e83` by `chipalooza3_as_delivered/book/build_book.py`, and each PDF names that commit in its footer.
  Paths of that repository appear in the Markdown as plain names, not links; in the PDFs every link goes to GitHub,
  pinned to the source commit.
- **Still in progress:** closing the verification gaps listed in each document under "Limitations" / "Not done". Both pads and the slot are checked on the extracted layout as representative subsets; ESD of both pads is checked as a representative subset; the harness has built the chip with this package (slot and pads identical in the final GDS; region LVS passes). The final chip DRC is complete: nothing in slot 16 or the pads. The round trip is checked on the schematic and on the extracted layout (representative subset). All nine verification gaps of 4 Dec are closed; what remains of each is listed in the documents. This
  branch is updated with each documentation build.
