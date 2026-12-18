# Changelog

## 0.2.9 — 2026-12-18

- Image tab → **🏷 Values on the views**: write DICOM header values on the views — fixed ones such as kVp or the reconstruction kernel, and per-slice ones such as the tube current, which change as you scroll. Search any header element by name or tag, or use the quick buttons. The CT dose tab's per-slice metrics can be shown too (water-equivalent and effective diameter, CTDIvol, SSDE, mA, mAs …). Choices are kept per modality; axial views by default (coronal / sagittal optional, showing the value at the crosshair's slice), bottom left or bottom right.
- CT dose tab: **📌 Show on the axial views…** puts Dw, CTDIvol, SSDE and the tube current of each slice on the axial views.
- Lesion tracking: **🔍 Why?** explains each match — the cost terms of the best candidates, the runner-up and margin, a confidence level, and why a lesion is new or gone; the expected place is marked on the views and the explanation is in the matching CSV / report.

## 0.2.8 — 2026-12-14

- Fixed: ORCA-MI did not open on some laptops with Intel graphics (e.g. Iris Xe, UHD 620): Intel's Vulkan driver crashed at start. On Windows ORCA-MI now draws with DirectX 12 by default (View → Graphics… can still choose Vulkan or OpenGL).
- If a start ever ends inside the graphics driver, the next start uses OpenGL by itself and keeps it; if the window cannot be opened at all, ORCA-MI starts again with OpenGL instead of closing without a message.
- AI segment and AI image enhancement tabs: **Install / repair AI environment** and **Check AI setup** on top, with whether Python was found.
- The slice position bar no longer hides under the fusion / segmentation sliders of a view; turn it on or off from the view's right-click menu (or Image tab → Display).
- Fixed on Intel graphics (e.g. Iris Xe): a view could show the whole slice as segmented or in the wrong colours (Intel's DirectX 12 driver drew the segmentation from the wrong picture). On Intel graphics ORCA-MI now draws with OpenGL by default (View → Graphics… can change it).
- Fixed: with OpenGL, the 3D view of a volume with more than 256 slices closed ORCA-MI; it now uses the full 3D size the graphics card allows and shrinks the volume only when needed.
- Segment tab, Threshold → label and Double threshold: "only inside a 3D box" is now near the top of each section. The box is shown on every view of the study (also the CT under a fused SPECT / PET), in a colour that stands out on the view's colormap, with handles: drag its edges to make it bigger or smaller; dashed on slices outside the box.
- Threshold → label with Live on: ✔ Keep / ✖ Cancel now sit right under the from / to values, with Keep in the accent colour and the preview's voxels / mL and label. A banner on the views offers the same buttons, and Enter keeps / Esc cancels.

## 0.2.7 — 2026-12-11

- Header & info search: a second field to search by DICOM tag: `(0055,0010)`, `0055,0010`, `00550010`, or a group alone (`0055`) for every tag of that group (handy for private tags); several tags separated by a space or `;`. Used together with the text search. Script / Python: `headersearch text=|tag=|all=1`.
- Header & info search: wildcards in the text search: `*` = any text, `?` = one character (e.g. `tomo*view`).
- Header & info search reads every file of the series (in the background; the first file shows at once): values that differ between files are all searchable ("k different values"), tags in only some files say "in m of n files". Long values are searched whole (hover to see all), and readable text inside binary values (e.g. Siemens CSA headers) is searched too.

- AI tab → ➕ nnU-Net opens an "Add an nnU-Net model" window: pick the trained folder (or the folder above it, or a fold folder); ORCA-MI reads the dataset, configurations, inputs, labels, folds and checkpoints, and you set the name, a nickname (name of the segmentations it makes), the modality, the folds, the checkpoint and GPU / CPU. Script / Python: `nnadd`.

## 0.2.6 — 2026-12-07

- Dosimetry: 🫁 Lung shunt fraction (Tc-99m MAA) section for SIRT planning. 3D SPECT(/CT): LSF = lung counts / (lung + liver counts) in the chosen masks, with volumes. 2D planar: geometric mean √(anterior · posterior) per organ, from a separate posterior image or from the second frame / slice of the anterior image; the posterior ROIs can be the anterior ones mirrored left-right, or drawn separately. One view only also works.
- Lung shunt fraction: lungs and liver can be any segments (several per organ, e.g. lobes); 🔍 Auto-pick chooses the segments named lung / liver; 🫁 Lungs + liver from the CT runs the low-dose CT organ models (set 3 lungs, set 5 liver) on the CT of the same study and chooses them; with more than one CT loaded you choose which CT. Shows the estimated lung dose (49.38 · A[GBq] · LSF / lung mass) and "→ Use in the SIRT dose" sets the lung shunt of the SIRT Y-90 section. Script / Python: `lsf …`.
- DVH: D10% and D90% ticks (small and large plot) mark them on every curve with their dose (cumulative: point with dashed guides to both axes; differential: dashed line at the dose).
- Window / level keys on every image: 0 = smart window, 9 = 1st–99th percentile, 8 = 2nd–98th percentile (PET / NM: of the body voxels; key 8 was p5–p95).
- Views: a slice position bar along the top of every axial, coronal and sagittal view (▼ cursor with the slice number, e.g. 14/30); Image tab → Display to switch it off.
- DICOM curation: 🆔 one folder per series / study (on by default) next to a folder level with SeriesDescription or StudyDescription: series with the same description but different UIDs no longer end up in one folder.
- AI segment: "tick all at…" in a group (e.g. the low-dose CT sets) ticks every model of the group with the same trainer or spacing at once.
- Fix: after installing or updating (installer run as administrator), ORCA-MI was started with administrator rights and Windows blocked dragging files and folders into it until it was restarted. It now starts as the normal user.
- Fix: creating the first body contour of a session could be slow with many models installed (the same Python was tested many times while looking for the yazdan package).

## 0.2.5 — 2026-12-03

- Model information: 📊 shows the network of a model next to nnU-Net's default 8 GB plan (the two U-Nets, a table and the ratios), in the AI tab (rows and right-click menu), the Find a model window and the model library, for models whose folder has the plot.
- AI segment: Modality filter (CT, CT localizer, PET (with PET/CT), SPECT (with SPECT/CT)) for the model list and the Find a model window. Models trained several ways show as one row with a version choice: the benchmark (8 GB plan) is the default and every other trainer says how much faster or slower it runs (e.g. ≈20× faster than the benchmark), also in the model library. The low-dose CT organ sets (HR 1 mm, LR 2 mm, ULR 6 mm) are one ULD CT task where you choose the spacing; the basket shows the spacing of each model.
- Reports: the lesion tracking report includes screenshots of the 3D views (with the lesion names) in the PNG folder, the HTML and the PDF; the report window has ☑ select all / ☐ deselect all.
- Lesion tracking: Side by side buttons (Two MPRs / Two 3D views) at the top of the tab put the baseline on the left and the follow-up on the right; ⟲ Reset lesion tracking starts again (images and segmentations stay).
- Lesion tracking: each suggested link and each lesion row has a 👁 switch (the crosshair goes to the lesion) and a 〰 lines switch (a dashed line joins the lesion across the side-by-side views, axial to axial, 3D to 3D, with its names, e.g. B1 ↔ F2). Both switch on and off with a click; "〰 Show the lines" turns all lines on or off.
- Lesion tracking: lesions grouped and filtered (new, disappeared, RECIST responded / not, PERCIST responded / not; per lesion, baseline → last time point), each with a description: organ, the vertebra it lies in or the nearest vertebra and its distance in cm, sizes, response and how it was matched. The groups and descriptions are also in the report.
- Lesion tracking: Link by clicking also works on the 3D views; when several lesions are under the click, the one seen first from that view is chosen.
- Lesion tracking: "✂ Crop to the body contour" when creating the organ / vertebrae maps (faster); a button hides or shows the organ masks.
- File → 🔄 Update patient database: every segmentation changed or made in the session and every image made here (AI results, filters …) is written into its study of the patient database (DICOM SEG / image series in the same study, or NIfTI next to image files; into an "ORCA-MI" folder, nothing overwritten), after a confirmation, and the database is indexed again.
- Reports: the HTML summary is also saved as a PDF (report.pdf, printed by Microsoft Edge or Chrome in the background; option "summary (PDF)").
- AI segment: the Run section's batch queue can be filtered by modality.
- Registration: the segment pickers (constraints and centring on segments) have a *this study only* tick, as in lesion tracking.
- Model downloads are arranged by category, modality and task (e.g. organs › PET › FDG); a PET-only model of a PET/CT task now shows as PET. Models downloaded with an earlier version are moved into the new folders on this PC automatically (nothing is downloaded again).
- Model library: the Segmentation tab has Lesions / Organs tabs and modality boxes (CT, CT localizer, PET, SPECT) with the number of models; the AI tab list has the same Lesions / Organs choice and a search box. Search: all words must match the name, task, modality, label names or words like vertebrae, kidney, low-dose, topogram; upper case, spaces and dashes do not matter.
- AI segment: ▶ Run queue runs every model of the basket on the ticked images; the basket shows readable model names and opens as tiles (name, category, light / benchmark variant, status).
- AI segment: adding a model to the basket selects it, and the Speed choice (Balanced …) applies to every model in the basket.
- AI models whose Python has no torch (e.g. the base conda) now run with a Python of this PC that has torch and nnU-Net.

## 0.2.4 — 2026-12-01

* **📦 Move models to a PC without internet** (Tools → *Move models to another PC*, also next to *Model library* in the AI tabs): export the nnU-Net, image-to-image and nnInteractive models you choose — and optionally the AI Python environment — into one zip, copy it (USB disk, network share) and import it on the other PC. The models appear at once in the AI tabs and the nnInteractive list with all their settings; nothing is overwritten.
* **Single time point dosimetry curves** (Dosimetry tab): activity, cumulative time-integrated activity and TIAC over time for every segment (Hänscheid's area-equivalent curve, Madsen dashed when a population half-life is set; hover for values; 💾 Curve CSV).
* **Administered activity** in single time point dosimetry: the table adds the TIAC (time-integrated activity coefficient) and the % of the administered activity at the scan; the CSV has the equivalent diameter and both TIACs.
* **Reliability notes** in single time point dosimetry: Lu-177 scan time compared with the preferred ~96 h, segments smaller than 30 mm (partial-volume effect) flagged, density other than 1 g/mL noted.
* **Threshold → label**: a histogram of the image right under the limits — drag the green (lower) or red (upper) line, or click to put the nearer limit there; a log value axis keeps wide PET images in Bq/mL readable. **🎯 Pick lower / upper** on the image like a colour picker (mean of a 2 mm sphere around the click), and limits from **percentiles** (e.g. p95–max, zeros left out).
* **Mask image to segments** (Image menu): the replaced voxels can now take a value you type or **🎯 pick on the image** (mean of a 2 mm sphere), or a **percentile** of the whole image, the kept voxels or the replaced voxels (zeros can be left out).
* **Tabs in a new order**: Image, Image info (was *Info*), Registration, Segment, 3D view, AI segment, AI image enhancement, Lesion tracking, Dosimetry, CT dose, Cardiac, Compare images, Prognosis, Scoring, Batch, Train AI, Results.
* **Simple mode**: the *More options* chips are now at the top of each tab, and a section you add opens right under them (no scrolling, nothing jumps).
* **🔎 Search in every menu**: File, View, Image, Segmentation, Tools and Help start with a search box; only the matching items stay.
* **Model library search**: keywords and a modality filter (CT, PET, PET/CT, SPECT, MR); models made for a small GPU show how much faster they run than the 8 GB benchmark (e.g. ⚡ 2 GB GPU · ≈4.5× faster).
* **Organ-guided lesion tracking on PET**: organs + vertebrae also on an FDG PET (new PET vertebrae model), and the missing models download from the online list right in the Lesion tracking tab.
* **Lesion tracking**: the CT vertebrae come from the new VerSeg (CT) model (TotalSegmentator is no longer used); for the chosen model spacing, every organ set and the vertebrae use the closest spacing available (2 mm, 4 mm, ULR …); the *lesions* list can show only the chosen image's study (*this study only*).
* **Light models** (⚡ light 2 GB / 4 GB, e.g. FDG PET lesions, vertebrae) are listed next to the benchmark 8 GB ones, with readable names.
* **🗂 Segmentations by study** (toolbar): each view shows only the segmentations of its own study (both studies when images of two studies are fused).
* **▢ Empty views** (image list): takes the images out of every view to drag new ones onto them.
* **AI segment tab**: *More options* at the top; *Move models to another PC* is one of them.
* **Model import** (Move models to another PC): the zip's list loads in the background with a spinner, the models are grouped by kind (foldable, with a tick per group), the list scrolls with *Import* above it, and the progress bar shows the file being written.
* Fusion: a PET fused with *All views* no longer appears on the CTs of other studies shown in the other views (1×3 layout); with Sync overlay off it goes on its own view only.
* Single time point dosimetry: the Madsen dose and Madsen / Hänscheid ratio are next to the Hänscheid dose again (they were pushed out of sight by long warnings); warnings are listed below the table.

## 0.2.3 — 2026-12-01

* **Count number of objects**: right-click on a segmentation in the image list → *🔢 Count number of objects*: the Segment tab shows for every label how many separate objects it has, the largest and the total volume (26 or 6 neighbours; 📋 Copy for Excel).
* **Label names of your own models**: a segmentation file `<image>--<model folder>--yzdnn.nii.gz` of a model in the AI tab gets the label names of that model (its dataset.json).
* **Ctrl+Z** undoes every segmentation change one step at a time, including each nnInteractive click, the 3D eraser and removed objects.
* Fixed: a model with "uldct" in its name (e.g. a lung lobes model) got the low-dose CT organ names; these names are now used only for the uldct organ sets and the combined organ map.

## 0.2.2 — 2026-11-30

* **Faster organ and vertebrae maps with 3–6 mm models**: organ-guided lesion tracking has a *Model spacing* choice (2–6 mm, default 4 mm), and Batch → CT dose + scan range now also uses a vertebrae model of the chosen spacing (`vertebrae_3mm` … `vertebrae_6mm`). Models of that spacing that are not on the PC: the 2 mm ones are used.
* **Fold the tool panel by hand**: with the panel pinned, click the open tab again and the panel folds to its column of tabs; click any tab to open it again at the same width.
* **Auto-hide** no longer hides the tool panel while you work in the *Find a model* window with its basket (or any window opened over the images).
* **Adding your own models** (Model library → Model folder): **🔎 Scan** lists the trained models of a folder, and **➕ Add…** adds one of them under a name you choose, with a comment shown with its information. *Scan and add all* still adds everything at once.

## 0.2.1 — 2026-11-26

* **nnU-Net engines** (AI segment → Run → Engine): **⚡ Fast (PyTorch)**, the default, does every nnU-Net step on the GPU — the first label of a whole-body CT is ready about 5–8× sooner than with nnU-Net's own predictor, with the same labels; **🚀 TensorRT (Rust)** runs the model without Python (needs the TensorRT runtime, about 3 GB, fetched once with *⬇ Get the TensorRT runtime*; the first run of a model builds its engine, 1–3 min); **nnU-Net (standard)** as before. The speed presets apply to every engine.
* **Image-to-image models** have the same choice (AI image enhancement → Run → Engine): TensorRT (Rust), Fast (PyTorch) and Standard, the same image.
* **Three AI tabs**: *Segment* (drawing and analytical tools), *🤖 AI segment* with a switch between **nnU-Net models** and **nnInteractive** (each shown in full, the model list always on top) and *✨ AI image enhancement* (the model list on top).
* The chosen engine and speed are marked **✔** and filled in their colour; the other choices are pale.
* Each AI tab has its own basket, run queue and progress bars.
* Speeds: **⚖ Balanced** is now 1 fold; the new **⚖ Balanced (5 folds)** runs every fold. Image-to-image models have the two Balanced choices too.
* Licence request: search the country list by typing.
* **Body contour → Create the bed contour** (CT): the CT table as label 2 "CT table" next to the body.
* Fixed: image-to-image models failed with "… is not a gzip file" (0.2.0); the standard image-to-image runner could leave a strip of the image empty; a TensorRT run no longer affects the next Python run.

## 0.2.0 — 2026-11-25

* **Diagnostic reference levels (DRL)** in Batch → ☢ CT dose + scan range: for every scan its DICOM tags (protocol, scanner, patient sex, age, weight, height …), the arm position, the NCICT phantom and scan range, and for PET / SPECT the injected activity × the ICRP 128 adult coefficient. A DRL summary grouped by any columns (median, quartiles; the third quartile is the DRL). Organ models of 2 mm or 3–6 mm (faster).
* **NCICT**: ORCA-MI finds NCICT on the PC (or you choose it) and writes its batch input (phantom matched to sex, height and weight; scan start / end from the scan range). NCICT is not part of ORCA-MI: every user needs their own NCICT licence.
* **nnU-Net about 3× faster on a GPU** for many images: the result is resized to the image on the GPU (the same labels as before). Database runs prepare their inputs in parallel.
* **AI tab**: the speed (Ultra fast, Fast, Balanced, Accurate) is also in the Run section; *⬇ download* in *Find a model* downloads the model at once, and the basket downloads the missing models.
* **Q.SPECT**: scanner > reconstruction > isotope > energy window (photopeak, e.g. Lu-177 113 and 208 keV) > CF. A scanner can have its serial number; an image of that scanner selects it, and an unknown scanner can be added from the image's DICOM tags.
* Segmentations of known models (low-dose CT organ sets 1–5 at 2–6 mm, the combined organ map, FDG organ sets, vertebrae) get their organ names when loaded.
* **150 label colours**: new labels take the next unused colour; label menu ⋯ → *Suggest a new colour*.
* **New look**: the *Silk* style (calm grey canvas, white cards, pill buttons, soft shadows) and the *Vivid* colours are the default; five new light themes; the theme lists can show only light or only dark themes.
* Batch tab: everything fits the panel (rows wrap, no text cut off).
* System monitor in the top bar: the load bars under CPU, RAM, GPU and VRAM are back in every style, thicker and coloured by load.
* Appearance: the colour theme is at the top, in two drop-downs side by side (light themes, dark themes).

## 0.1.9 — 2026-11-23

* **Batch → ☢ CT dose + scan range**: for each CT, the upper and lower anatomical boundary of the scan (from the organ and vertebrae maps, made first when missing), then CTDIvol, DLP, SSDE and an effective dose estimate for the whole scan and per body region (head, neck, chest, abdomen, pelvis, legs). One CSV row per CT.
* The vertebrae model of TotalSegmentator can be downloaded from the Batch tab after accepting its licence (Apache-2.0).
* **Lesion tracking**: two methods, *Conventional* (registration) and *Organ-guided* (no registration): organs only (CT or FDG PET) or organs + vertebrae (CT). Choose the CT (or PET) of each time point and create the organ and vertebrae maps right in the tab. The report explains how each lesion was matched.
* **Right-click on an image → Create body contour**: min / max suggested from the modality and the histogram, and *Remove the CT table* (ticked by default) keeps the table out of the contour.
* **AI tab**: *Find a model* by kind (organs, lesions …) in a guide window, a basket of the chosen models, short model information on hover and right-click; adding your own models is in its own folded section.
* **Simple mode** shows fewer sections at once: Image (window / level, fusion), Segment (segmentations, labels, manual tools); configuration, patient & study and lesion spill-out are folded.
* Register tab: separate sections to align image centres, align on segmentations and align by picked points.
* Dosimetry: *Convert image to dose*. CT dose tab: sections for exposure, size options, regional CTDIvol, curves and density map. Compare tab: own sections for the gamma map and the NPS.
* **DICOM curation**: *Stop* stops at once (also inside a folder being converted); PET SUV uses the scanner's own factor when there is one (image already in SUV, Philips SUV scale factor), else dose, weight and decay; *Start immediately* (read, copy and convert patient by patient) or *Organize first*; progress in % with the time left and what is being done now; a decode table (old and new address of every file, with the patient) and one summary workbook of all patients (studies, dates, follow-up, modalities, tracers), studies and series. RT structure sets are converted to NIfTI too (a label map on the grid of their image, with the ROI names); drag the folder-name tags left and right (✕ removes a tag), a *Tracer* tag for PET / NM, and *Stop* stops at once.
* Hovering a drop-down, box or button changes only its colour: the panels no longer shake.
* Moving a window between two monitors with different scaling: the size changes once, when you let go of the window on the new monitor (no more blinking on the way, also with a fast mouse).
* **Segment / score a database**: PDF or text documents of a case (physician report, disease description) shown to readers under *Additional information*, readable in a large window; on or off per reader.

## 0.1.8 — 2026-11-22

* **Right-click a colour bar** on any view for the window presets of that image's modality (CT, PET / SPECT), and its colours.
* CT: new **Abdomen** window (C 50 / W 400, key 9).
* **Visible frames** around every text box, number box, drop-down, tick box and radio button, in every theme and surface style (e.g. the licence request form).
* Tool panel tables (e.g. Dosimetry → SIRT): the names on the left are shown in full instead of a few letters, and drop-downs use the width of the panel.
* Tool panel: a row that continues on the next line no longer overlaps the row below (e.g. the nuclide in single time point dosimetry), and a wide row no longer pushes the following sections past the panel's edge.
* Segment tab: the segmentation name box grows with the panel.
* 3D view: untick **Use image window** (3D view tab → Transfer function) for a window of its own: right-drag, colour bar, presets and keys on the 3D view then leave the slices and fusions as they are.
* **Drag an image onto a 3D view**: it is shown in that view only, without asking for its role. In *Two MPRs side by side* the three slice views of that MPR keep theirs (e.g. CT with fused PET, and the PET in 3D).

## 0.1.7 — 2026-11-21

* Auto-hidden panels: a new **mini** button next to the pin and push / over. While hidden, the tool panel leaves a narrow strip with every tab's icon and name, the image list a narrow strip with one small card per study (date, modalities, name). Click a tab or a study to open the panel there; keep the mouse on the strip to open it.
* Segment a database: **👍 Good as it is — approve & next** when the studies start from a segmentation (another reader's, a file's or an nnU-Net model's): it is saved unchanged, marked approved (column *approved* in the summary CSV), and the next study opens.
* Tools → 🏥 **New segmentation database from the patient database**: choose the images by modality (e.g. PET + CT), tick the studies, pick the series where a study has several, and ORCA-MI writes the database (NIfTI, PET in SUV, case folders without names); then the usual set-up opens for labels, questions and readers.
* Segment a database: each reader can **start from** a different point (scratch, another reader, nnU-Net), in the set-up's readers table and in the Everyone shortcut's "who is segmenting?" window.
* Segment a database: readers who start **from scratch** are not asked the score questions (nothing to judge yet).
* Segment a database: **summary of all readers** (`_segmentations/summary_all_readers.csv`, updated at every save); **Tools → 📊 Segment a database results** shows every reader's time spent, time of day, normal / approved cases and scores (means and the distribution of each score) as tables and charts in the Results tab, which can be saved as JPEG / PNG, Excel and CSV, and each reader is asked once whether the **time of day** and the **time spent** may be recorded (two separate choices; otherwise only the date / no duration).
* AI group of the toolbar: choose the image nnInteractive segments (*the image I click on* or a loaded image) and **✔ Next** (next object), without opening the Segment tab. The *⚡ Speed up* options (AI tab, nnInteractive) are now a foldable section.
* 3D view: with *Use image colormap* off (3D view tab), the colour bar of the 3D view and its right-click *Colormap* change only the 3D view's colours; the 2D views keep theirs.
* Narrow tool panel (laptops): rows with drop-down menus (e.g. the segmentation and label pickers of the spill-out correction) continue on the next line instead of being cut off.
* Segment tab: **Threshold → label** and **Double threshold** can be limited to a **3D box** (📦 only inside a 3D box; drag its edges on the views, as in Crop).
* nnInteractive *Segment on* (Segment tab and AI toolbar group): lists only the images shown on the views, grouped by study and then series.
* The segmentation opacity slider is on every view that shows a segmentation (also another image's); right-click it for **outline / filled in this view**.
* Image list: a long segmentation name continues on the next line instead of widening the panel (the panel can be made narrow again).
* nnInteractive: **✖ Cancel** on its progress banner stops a long step (or the loading) at once and frees the CPU / GPU.

## 0.1.6 — 2026-11-20

* Segment a database and Score a database: a **"Set it up yourself"** shortcut next to the readers' and the everyone shortcuts. It opens the set-up window with the database folder already chosen (as Tools → Segment / Score a database), where anyone sets their own name and options. Always written in the database folder; a tick puts it on the Desktop too.

## 0.1.5 — 2026-11-20

* Double-clicking a DICOM file (Open with ORCA-MI) opens its whole folder in the DICOM browser, as if the folder were dropped: choose the series to load.
* Info tab: geometry, patient and header values use the whole width of the panel (they were cut short, even in a wide panel); the nickname box is as wide as the panel.
* The colourful appearance is on for new installations (Settings → Appearance).

## 0.1.4 — 2026-11-19

* Segment a database and Score a database: choose the **3D colormap** of the readers' 3D view (same as the image, or any colormap), next to the choice of the image shown in 3D (PET / SPECT or CT / MR). Script option `cmap3d=` and command `cmap3d`.
* Windows only: the Linux (Ubuntu) test version stays at 0.1.3 (download it from the v0.1.3 release).

## 0.1.3 — 2026-11-19

* 🙂 Simple and 🛠 Expert mode (switch at the right of the menus): in Simple mode every tab shows its basic options and the others are *More options* chips (click to show a section, click again to hide it). New installations start in Simple mode; updates keep Expert mode (every option at once, as before).
* 🕶 Anonymize DICOM → ↩ Re-identify: undo the anonymization with the decode file, into a new folder, also for what was made from the anonymized images (DICOM SEG / RTSTRUCT, NIfTI segmentations, annotations, result tables): names, IDs, birth dates, emptied fields and original UIDs come back (so later segmentations point to the original images), with the original folders or a patient / study / series structure. The decode file now also keeps the original paths, the emptied values and every UID (needed for a complete re-identification).
* 📁 Folder view (Tools, or 📁 Show in ORCA-MI next to the output of the anonymizer, re-identify and DICOM curation): a folder as a live tree inside ORCA-MI, so session recordings can show what a tool writes; names can be hidden for the video.
* 🐧 Linux (Ubuntu) test version: `ORCA-MI-0.1.3-ubuntu.tar.gz` in this release (same program; no session recording, system monitor or automatic updates).

## 0.1.2 — 2026-11-18

* Several files dropped at once: 🖼 All as images / 🎨 All as segmentations in one click.
* New segmentations get colours different from the other segmentations of the same study (on by default; files with their own colour table keep theirs).
* 🏷 Segment name guide: right-click a view (2D or 3D) → Show segment name guide: a line in each segment's colour to its name at the edge of the view.
* Fix: AI set-up with new NVIDIA drivers (2026, e.g. 610): the GPU's CUDA version is found again, so the CUDA build of PyTorch is installed instead of the CPU one; choosing a CUDA build after a CPU one now really replaces it.
* Fix: links in ORCA-MI (start page, About, NEMA window) open in the browser; Help → 🌐 ORCA-MI website (orca-mi.github.io) and 🐙 ORCA-MI on GitHub.

## 0.1.1 — 2026-11-18

* Updates: ORCA-MI looks for a newer version when it opens (with your consent to notifications) and installs it for you (downloaded installer checked with the author's signature); Help → ⬆ Check for ORCA-MI updates. Downloads are now on the GitHub releases page and on orca-mi.github.io.
* Tools → DICOM curation & conversion → Curate tab: organize PACS exports (e.g. syngo.via) into folders from DICOM header tags (patient, study, date, series …), DICOM copied / moved / left, NIfTI + Excel optional, preview, undo, parallel. The batch converter window is now *DICOM curation & conversion* (one Tools entry, opens on the tab used last; the NIfTI options are a foldable section on the Convert and Curate tabs instead of an Options tab).
* Tools → 📈 Scanner calibration & QC: PET and SPECT calibration phantoms (moved from the NEMA IEC window, which keeps a link) and a history per scanner (found from the DICOM header): calibration and NEMA IEC results (📈 Save to scanner history) compared with the previous and a reference record, your own ± % tolerances, EARL1 / EARL2 bands for ¹⁸F-FDG PET (hide each with one click), charts per sphere and over time, JSON export / import, Excel report.
* Recording: virtual cameras (NVIDIA Broadcast, OBS, Logi Capture …) can be chosen as the camera.
* Licence 1.1: personal licence file and trial (1a), orcami.py and the examples under MIT (2a), data and privacy (5a).
* Fix: removing a fusion with the view's ✖ (or using the view's own buttons and sliders) no longer moves the crosshair.
* Fix: on a PC with two monitors that use different Windows scaling, the interface no longer keeps switching between big and small on first start (the automatic size waits until it is stable and is kept after a few changes).

## 0.1.0 — 2026-11-16

First public version.

* Session recording for training videos (MP4 with microphone, camera picture-in-picture, pointer, pressed keys,
  watermark, four qualities up to 3840 px / 30 fps); 🎞 picture viewer for GIFs (play, pause, speed, zoom).
* French interface; menus by category; colormap on right-click of any image; NEMA IEC window size.
* Python: numpy arrays and SimpleITK images load directly; new script commands `viewports`, `showall`, `fuseall`,
  `image3d`, `measurements`; colormap names in scripts ignore case, spaces and dashes; example `00_load_images.py`.
* Brush up to 128 mm (B or Alt + wheel); ruler ends can be dragged; Z selects the zoom tool.
* Segmentation opacity per view (the ▦ Seg slider of each view, ↺ back to the segmentation's own; saved with workspaces).
* Licence: a free personal licence file per computer, 7-day trial without one.
* Video tutorials on YouTube: [youtube.com/@ORCA-MI](https://www.youtube.com/@ORCA-MI) (Help → ▶ Video tutorials, About, welcome page).

* Viewer for DICOM (CT, MR, PET, SPECT, X-ray, US, RTSTRUCT, RTDOSE, SEG), NIfTI, NRRD, MHA/MHD and more;
  layouts up to 3×3, MPR, PET/CT and SPECT/CT fusion, GPU 3D, 4D cine, hanging protocols, patient database.
* Segmentation by hand, threshold and region growing, nnInteractive, nnU-Net, iterative PET lesion segmentation,
  body contour; SUV, MTV, SUVpeak and TLG per segment.
* Dynamic and multi-time-point PET/SPECT (time-activity curves, Patlak, effective half-life), CT dose,
  cardiac 17-segment model, dosimetry (DVH, SIRT Y-90), registration, image comparison, lesion tracking
  (RECIST 1.1, PERCIST 1.0) and report folders.
* Export to DICOM for the PACS (images, SEG, RTSTRUCT, SR), figures and GIFs, CSV and Excel.
* Autosave and crash recovery, reader studies, scripting and Python API (`orcami.py`).
* One-click AI environment installer, model library, nnU-Net training and nnInteractive fine-tuning.
* Models download fold by fold (choose which folds, add or remove folds later); fold check boxes for nnU-Net and
  image-to-image inference; GPU memory released after every inference.
* Trained and fine-tuned models, their data and evaluation stay on the user's computer.
* Help → 🌐 ORCA-MI on GitHub.
* Image → ☢ Q.SPECT: quantitative SPECT with a library of conversion factors per scanner, isotope and
  reconstruction (kept across updates, JSON export / import); also in the Image tab → PET / SPECT.
* Image → ⏳ Decay correction: activity calculator between two times (Bq … Ci, 36 radionuclides) and decay
  correction of a whole PET / SPECT image to a target time; dates as yyyy.mm.dd hh:mm:ss or with a calendar.
* Image → 🔢 Values: convert the data type (float32 / float64 / int32 / int16 / uint16 / uint8), clip, normalize
  (0 … 1 or any range, from min/max, min/p99, p1/p99 or entered values) and exact histogram percentiles; the
  histogram in the Image tab marks the 99th percentile.
* View → 🖥 Graphics: GPU (power-saving on laptops by default), graphics API, VSync — for windows that blink.
* Segment tab: deleting a label works (it was re-created when it was the active label).
* Saving: a CT is written as int16 only when every value is a whole number in range (before, only a sample was checked).
* New look: Segoe UI type scale, Fluent icons, a toolbar in named groups, a progress line and job chips, notifications
  with icons; the tool panel has a rail of coloured icons with the tabs' full names (Compare images, Lesion tracking …)
  and is wider; viewport text never overlaps; empty pages say what to do; a new welcome page.
* View → 🎨 Appearance and styles: five styles (ORCA Standard, Clinical reading room, Research compact, Presentation,
  Soft teal), density, corners, surfaces, accent colour, reading room, tool panel icon size (also View → ▥ Tool panel icons).
* The NEMA IEC and DICOM converter windows follow ORCA-MI's colours.
* Your country: a separate, optional question at the first start, sent once (Windows' region setting only).
* Layouts: two MPRs side by side (two images, each axial / sagittal / coronal / 3D), 4 × 4 and 5 × 5.
* Segment tab: Morphology & cleanup choose their segmentation and label (or every label); region growing key Shift+R.
* Register tab: 📉 loss curve of the last registration; ☑ Select all to combine registrations.
* File → 💾 Save images, segmentations, registrations (several at once, into one folder); 🛒 export basket from the
  image's right-click menu; File → Save workspace with copies of every image (opens without the original files).
* AI models: folders below the task (scanner, dose …) are their own levels; model folder names shown in parts
  (swin · light · 2.0mm · 96 · 15703K · 3D); a model already downloaded, also under an earlier name, is not downloaded again.
* Dose tab: ✖ Remove colour wash; the dose as an image in Gy (new image or overwrite).
* Tools → 🎯 NEMA IEC phantom analysis: the NEMA IEC body phantom tool built in (contrast recovery, background
  variability, SPECT calibration, PDF / Excel reports), with images from ORCA-MI, ROIs to and from ORCA-MI
  segmentations and the calibration saved as a Q.SPECT conversion factor; several ORCA-MI images sent at once with
  their roles, colormaps and windows; Smooth display toggle (key I).
* Tools → 🗂 Batch DICOM → NIfTI conversion: the Yazdan DICOM converter built in (folder trees, Excel header tables,
  PET SUV, gantry tilt and uneven spacing correction, renaming, dcm2niix).

Downloads: [installer](download/ORCA-MI-0.1.0-setup.exe) ·
[portable zip](download/ORCA-MI-0.1.0-portable.zip)
