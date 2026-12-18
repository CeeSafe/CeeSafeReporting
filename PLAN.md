# CeeSafeReporting: the FastReport port plan

**Source:** `~/dev/CosmoDesign/CosmoPdf/FastReport/src/FastReport.Core` (CosmoReport.Core: about 16k lines of C#), and the
exporters it is used with, `~/dev/CosmoDesign/CosmoPdf/src/CosmoPdf.FastReport` (about 18k). **Target:** CeeSafe packages
in this directory. **First use:** printing IPos's invoices and receipts from the CeeUI port (`../iMurshisoft`).

## Decisions (the owner, 2026-11-18)

- **Invoice first.** Port what `PosInvoice.frx` (the thermal receipt) and then `MyInvoice.frx` (the A4 ZATCA invoice) and
  `VoucherView.frx` need, each checked against CosmoReport's output for the same data; then widen to the rest of
  FastReport.Core step by step.
- **Outputs:** a screen preview (CeeUI), PNG, ESC/POS bytes, and PDF. Bluetooth itself is not this package's: CeeSafe
  has no Bluetooth API yet.
- **Scripts:** an FRX's ScriptText (C#, compiled with Roslyn by CosmoReport) is not run. The program registers CeeSafe
  handlers by event name (`"Data1_BeforePrint"`), which the engine calls with the band as printed, as CosmoReport calls
  the script's.
- **Text and pixels come from CeeUI:** its font reader, OpenType shaping, bidi, rasterizer and image decoding. The
  report engine itself does not need a window, so it runs headless (a server, a command line) as well.

## What CosmoReport does (as read, 2026-11-18)

- **Load:** `FRReader` reads the XML into a generic tree and makes an object per element from a type registry;
  `Report.Deserialize` reads the Dictionary, the styles, the ScriptText and the pages. Attribute syntax is
  `Utils/FrxFormatParser.cs` (fonts `"Arial, 12pt, style=Bold"`, colours, border lines, alignments). Positions are
  pixels at 96 dpi; paper sizes and margins are millimetres.
- **Data:** the Dictionary's data sources are only a schema. The rows come from the program (`RegisterData`, or JSON),
  nested objects as dotted paths; a band whose DataSource is a child collection (`LineItems`) gets it from its parent's
  current row. `Row#` is the band's row number. A Total accumulates on the rows of its Evaluator band and resets after
  its PrintOn band.
- **Expressions:** no arithmetic; text is literal and `[..]` segments, each resolved in order: system variables (Page,
  TotalPages#, Row#, Date), variables, parameters, totals, aggregates, the functions FormatNumber, FormatPercent,
  FormatCurrency, FormatDateTime, IIf and Choose, then data paths. Comparisons only. A text's Format formats its value.
- **Engine:** per page, the page header, then the groups and data bands (`ShowBand`: evaluate, grow or shrink, break the
  page if it overflows, the BeforePrint handler, add at its place), subreports inline, child bands, footers; TotalPages
  is filled in after the run. The result is prepared pages: cloned bands at absolute positions with their text evaluated.
- **Export:** an exporter walks the prepared pages band by band. ImageExport draws at a resolution (203 dpi for a thermal
  printer); EscPosExport is ImageExport with its own page encoding; the PDF exporter writes through CosmoPdf.

## Steps

Each step is built, tested and committed before the next. "Parity" means: the same FRX and the same data (the
ZatcaTest sample, as JSON) through CosmoReport and through this port give the same pages, compared as prepared-page
dumps (bands, positions, texts) and as pixels.

1. **Load.** An XML reader (UTF-8, attributes, entities, CDATA, comments). The FRX object model for the elements the
   two invoices use, its attribute parsers and units. Test: both FRX files load, and a dump of the model matches
   CosmoReport's for the same file.
2. **Data, expressions and formats.** A data source over a JSON value (dotted paths, child arrays, the current row);
   the expression evaluator's resolution order and functions; Totals; the Number, Percent, Currency, Custom, Date and
   Time formats as .NET writes them. Tests against values CosmoReport gives.
   *Done.* The data is the server's object as JSON, typed by the report's Dictionary (a number it does not type is a
   decimal with a point, an integer without). Every text of PosInvoice and the server's MyInvoice, at the header and at
   each line item, and a list of functions, comparisons and custom formats, are CosmoReport's. Known differences: a
   whole object printed ("[Header.CompanyInfo]") is the C# class name there and empty here; a custom numeric format
   with sections (";") or an exponent is written as the value's ToString. Totals and aggregates accumulate as
   CosmoReport's do; they are compared with it in step 3, where the engine feeds them rows.
3. **The engine.** Pages, page header and footer, groups, data bands with header and footer, child bands, subreports,
   CanGrow and CanShrink (text measured with CeeUI), page breaks, TotalPages, and the host's event handlers. Test:
   PosInvoice.frx's prepared pages match CosmoReport's.
   *Done.* The engine (src/engine.cee) is ReportEngine's: pages, page and column headers and footers, the headers
   and footers in scope that repeat, groups (KeepWithData, KeepTogether's roll back), data bands with header, footer,
   details, child (CompleteToNRows, FillUnusedSpace), PrintOnBottom, StartNewPage, subreports in place, multi-column
   flow, totals and aggregates, highlights, CanGrow and CanShrink, the PrintOn filter and [TotalPages] at the end.
   Scripts are the program's handlers by event name. Text is measured by a line counter the program gives (step 4
   gives CeeUI's); without one a text counts its newlines, as CosmoReport does without its bridge. The prepared
   pages of all three reports, with 7 items and with 45 (three A4 pages), are CosmoReport's, line for line.
   Not yet: a table taller or wider than the page (TryEmitBandAsTableSlices; the engine stops), hierarchical bands
   (IdColumn), relations, Visible/Printable expressions, check boxes, containers, matrices, charts. CosmoReport's
   printed copies of a table share its rows (a table printed twice shows its last values twice); the port copies them.
4. **Pixels.** Rendering prepared pages with CeeUI: text (shaped, right to left), borders, fills, tables with spans,
   lines, pictures, and QR codes (a QR encoder, written here). PNG output (a PNG encoder). Test: PosInvoice.frx at 203 dpi,
   monochrome, against CosmoReport's ImageExport.
   *Done.* The pages of PosInvoice, MyInvoice and the server's MyInvoice, with 7 items and with 45 (three A4
   pages), are CosmoReport's ImageExport pixels, text included, every one: the canvas draws as RgbCanvas, the QR
   codes are CosmoPdf's modules, text is laid out as CosmoFonts lays it (wrapped at spaces, aligned in its box) with
   Arabic in its presentation forms, shaped by ceeui, and its outlines read from the font's glyf table and filled
   as ImageExport fills them. Growing texts are measured as CosmoPdf measures them (FontMeasure.LineBreak).
   The reference had five faults of its own, fixed on branches beside the repositories (not pushed): CosmoPdf's
   fix/image-export-text (glyphs filled one contour at a time with the winding reversed, so letters came out as
   their holes; Arabic reordered twice; aligned text pushed out of its box; "\r" drawn as a missing glyph) and
   CosmoFonts' fix/arabic-positional (positional features run again after the presentation-form pass; marks GPOS
   did not attach moved off their base). The harness builds against ~/dev/CosmoDesign-fix, which holds the two.
5. **ESC/POS.** The page as raster commands, as EscPosExport writes them. Test: the same bytes as CosmoReport's.
   *Done.* src/escpos.cee: the printer reset and 24-dot spacing, each page in ESC * 33 bands, the feeds and the cut.
   The receipt, the 45-item receipt and three A4 pages are CosmoReport's bytes, every one.
6. **Preview and print in IPos.** A CeeUI view of the pages; the receipt's ESC/POS for the printer once there is a way
   to send it.
   *Done.* IPos (iMurshisoft) shows a saved invoice's Receipt and A4 pages, saves them as PNG and the receipt as
   ESC/POS. RenderOptions.paper draws each band where the engine put it on the whole paper (a page's footer at its
   foot), receipt() packs them as ImageExport does. Text at 90° and 270° is drawn turned (CosmoPdf's ImageExport
   too). addSystemFamily finds a report's fonts on the system. Sending to a printer waits for CeeUI.
7. **MyInvoice.frx and VoucherView.frx.** A4: what they add over the receipt (watermark, PrintOnBottom, the subreport's
   page, more formats, Arabic company lines).
   *Done.* VoucherView's pages, on one page and over two (its header repeated, PrintOn="RepeatedBand", the lines a
   band nested in the voucher's), are CosmoReport's, prepared and in pixels; MyInvoice's were already. preparePages
   takes the time [Date] prints (CosmoReport's Report.Now). A bold or italic face's missing characters come from a
   regular face (CosmoReport's ImageExport too). The pen moves as CosmoFonts' (letters to the next letter, marks off
   it: CeeUI's ShapedGlyph.advance). IPos prints vouchers.
8. **PDF.** A PDF writer (pages, text with embedded font subsets, images, vector lines), enough for the invoices; the PDF/A-3
   parts ZATCA needs after that.
   *The PDF is done.* exportPdf (src/pdf_export.cee) is CosmoPdfExport with its defaults: the writer is CosmoPdf's
   PdfWriter (src/pdf_writer.cee), each face embedded as its WriteType0Font embeds it (src/pdf_font.cee: the file
   with unused glyphs zeroed, the used glyphs' widths, a ToUnicode CMap), text laid out as its RenderText lays it
   (presentation forms, LineBreak, ReorderForDisplay, cmap glyphs, no kerning), the XMP metadata from ReportInfo. The
   receipt, the server's MyInvoice and the voucher, short and long, dump object for object as CosmoReport's PDFs do
   (tests/expected/pdf, written by the harness's `pdf` mode, streams inflated), and Poppler draws the two files to the
   same pixels. The deflated bytes differ (fixed Huffman codes here, zlib's there).
   *One intended difference (2026-12-18):* a character the text's face lacks is written in the first regular face
   that has it, in the order the faces were given, as the image export draws it (Fonts.add's fallbacks); CosmoPdf
   wrote glyph 0, a box. It showed on Linux, whose stand-in for Arial (Liberation Sans) has no Arabic, so an Arabic
   report was all boxes there. Of the expected dumps only the long voucher's (VoucherView.voucher30) changed: one
   Arabic word in Arial Italic, which macOS's has no Arabic for, is now written in Arial's regular face, as the
   image export already drew it. That dump was edited to this, after reading the difference (23 lines: the word's
   font, position and glyphs, and the two faces' widths and ToUnicode entries).
   *PDF/A-3b is done.* exportPdfWith(PdfOptions.archival(now, offset, files)) is PdfCompliance PdfA_3b with
   AddEmbeddedXML (src/pdf_a.cee): the sRGB ICC profile as the output intent, the pdfaid XMP, the invoice's XML as
   its source file (Names, AF), the MD5 of the XMP as the trailer's ID. CosmoPdf wrote no binary header comment and no
   ID (ISO 19005-2 6.1.2, 6.1.3) and dated the file by the clock; fixed on its branch (PdfA.WithClock,
   CosmoPdfExport.Now) and matched. Not yet checked by a PDF/A validator (veraPDF).
9. **The rest of FastReport.Core,** by what reports in use need: other objects, styles, aggregates, relations, columns,
   KeepTogether, and the other exporters.

## A reference harness

`reference/` holds a small .NET program (not part of the CeeSafe packages) that runs CosmoReport on the same FRX and data
and writes what the tests compare: the data as JSON, prepared-page dumps, PNGs and ESC/POS bytes.
