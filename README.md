# Visual Product Matcher - Lens feature

Features:
- Upload or paste image URL
- Draw a bounding box (click & drag) over the object you want to shop for
- MobileNet classifies the selected region (human-readable labels) and computes an embedding
- Finds visually similar products from the catalog and shows descriptions + Buy link placeholders

Run:
1. npm install
2. npm run dev
3. Open http://localhost:5173

Notes:
- For best results use clear photos with the object centered in the box.
- Cross-origin image URLs may be blocked; prefer Unsplash or local uploads.
- For production-level search accuracy, replace MobileNet with a CLIP model and use a vector DB.
