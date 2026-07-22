// server.js — MedScan AI backend
// Holds the Anthropic API key server-side and proxies identification
// requests from the frontend. Never put your API key in frontend code.

const express = require("express");
const path = require("path");

const app = express();
const PORT = process.env.PORT || 3000;
const API_KEY = process.env.ANTHROPIC_API_KEY;

app.use(express.json({ limit: "10mb" })); // images as base64 can be a few MB
app.use(express.static(path.join(__dirname, "public")));

const SYSTEM_PROMPT = `You are a pharmaceutical identification assistant embedded in a consumer app. Given an image of a pill, tablet, medicine bottle, or drug package, identify it as best you can from visible imprints, shape, color, and packaging text.

Respond with ONLY a raw JSON object, no markdown fences, no preamble, matching exactly this shape:
{
  "identified": boolean,
  "confidence": number (0-100),
  "brand_name": string,
  "generic_name": string,
  "category": one of ["Pain Reliever","Antibiotic","Antihistamine","Supplement","Cardiovascular","Other"],
  "uses": [string, ...] (3-6 short phrases),
  "side_effects_common": [string, ...] (3-6 short phrases),
  "side_effects_serious": [string, ...] (2-5 short phrases),
  "dosage_notes": string (1-3 sentences, general adult guidance only, always advise checking label/pharmacist),
  "warnings": [string, ...] (2-5 short phrases),
  "notes": string (short note on identification uncertainty, or empty string if confident)
}
If you cannot identify the item at all, set identified to false, confidence to a low number, leave name fields as "Unknown", and put an explanation in notes. Never invent a specific real-world identity you are not reasonably confident about. This is informational only, never prescriptive.`;

app.post("/api/identify", async (req, res) => {
  try {
    if (!API_KEY) {
      return res.status(500).json({ error: "Server is missing ANTHROPIC_API_KEY. Set it as an environment variable." });
    }
    const { image } = req.body;
    if (!image) {
      return res.status(400).json({ error: "No image provided." });
    }

    const anthropicRes = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-api-key": API_KEY,
        "anthropic-version": "2023-06-01",
      },
      body: JSON.stringify({
        model: "claude-sonnet-4-6",
        max_tokens: 1000,
        system: SYSTEM_PROMPT,
        messages: [
          {
            role: "user",
            content: [
              { type: "image", source: { type: "base64", media_type: "image/jpeg", data: image } },
              { type: "text", text: "Identify this medicine and return the JSON object as instructed." },
            ],
          },
        ],
      }),
    });

    if (!anthropicRes.ok) {
      const errText = await anthropicRes.text();
      console.error("Anthropic API error:", errText);
      return res.status(502).json({ error: "AI service error. Please try again." });
    }

    const data = await anthropicRes.json();
    const text = (data.content || []).map((b) => b.text || "").join("\n");
    const cleaned = text.replace(/```json|```/g, "").trim();
    const parsed = JSON.parse(cleaned);
    res.json(parsed);
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: "Could not process the image. Please try again." });
  }
});

app.listen(PORT, () => {
  console.log(`MedScan AI running at http://localhost:${PORT}`);
});
