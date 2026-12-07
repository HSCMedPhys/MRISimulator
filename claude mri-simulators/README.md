# MRI Simulators

Browser-based MRI teaching simulators (no build step, no dependencies).

- `brain/` – real ICBM 152 brain: SE/FSE/IR/GRE/DWI/mDixon, k-space corruption, susceptibility, spin physics module, quiz.
- `abdomen/` – abdominal MRI from a real CT abdomen (TotalSegmentator test data, Apache-2.0) with simulated MR contrast, liver lesions, Gd phases, fatty liver, iron, motion.

The pages load their `.b64.txt` data with `fetch`, so serve over HTTP (GitHub Pages works; `file://` does not):

    python3 -m http.server   # then open http://localhost:8000

Educational use only; images are simulated and not diagnostic.
Check the licences of the source data (ICBM 152, TotalSegmentator) before redistributing.
