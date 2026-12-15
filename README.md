# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** https://snapinventory-6ltzmarvcwyi4yxgslrqw4.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
I chose confidence thresholds of 0.25 and 0.75. At 0.25, the model detected more objects (including uncertain or background items like extra chairs/keyboards), whereas at 0.75, the total count dropped because only high-certainty items (like monitors or laptops) were kept.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   The filter_detections()[filters them based on the confidence of the model] and detect_objects()[detect the images] . It loops through all predicted bounding boxes and keeps only the detections whose confidence score is greater than or equal to the chosen threshold.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   f the threshold is too low, the system records false positives (counting background clutter or shadows as real stock), inflating inventory numbers. If it is too high, it misses valid items that are partially hidden or poorly lit, causing stock undercounts and unexpected shortages.
