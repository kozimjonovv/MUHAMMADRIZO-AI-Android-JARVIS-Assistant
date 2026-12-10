import "dotenv/config";
import express from "express";
import OpenAI from "openai";
import path from "node:path";
import { fileURLToPath } from "node:url";

const app = express();
const __dirname = path.dirname(fileURLToPath(import.meta.url));
const PORT = process.env.PORT || 3000;

app.use(express.json({ limit: "1mb" }));
app.use(express.static(path.join(__dirname, "public")));

app.get("/api/health", (_req, res) => {
  res.json({ ok: true, configured: Boolean(process.env.OPENAI_API_KEY) });
});

app.post("/api/chat", async (req, res) => {
  try {
    const { messages, language = "uz" } = req.body ?? {};
    if (!Array.isArray(messages) || messages.length === 0) {
      return res.status(400).json({ error: "Xabarlar topilmadi." });
    }
    const clean = messages.slice(-12).map((m) => ({
      role: m.role === "assistant" ? "assistant" : "user",
      content: String(m.content ?? "").slice(0, 6000)
    })).filter((m) => m.content.trim());

    if (!clean.length || clean[clean.length - 1].role !== "user") {
      return res.status(400).json({ error: "Oxirgi xabar foydalanuvchi xabari bo‘lishi kerak." });
    }
    if (!process.env.OPENAI_API_KEY) {
      return res.status(503).json({ error: "AI hali sozlanmagan. Serverga OPENAI_API_KEY qo‘shish kerak." });
    }

    const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
    const languageNames = { uz: "Uzbek", ru: "Russian", en: "English" };
    const response = await client.responses.create({
      model: process.env.OPENAI_MODEL || "gpt-5.5",
      instructions: `You are MUHAMMADRIZO AI, a helpful, respectful assistant. Reply in ${languageNames[language] || "Uzbek"} unless the user explicitly requests another language. Be clear, accurate, and concise. If unsure, say so.`,
      input: clean
    });
    res.json({ reply: response.output_text || "Javob yaratilmadi." });
  } catch (err) {
    console.error("Chat error:", err?.message || err);
    res.status(500).json({ error: "AI javobida xatolik yuz berdi. Server sozlamalarini tekshiring." });
  }
});

app.get("*", (_req, res) => res.sendFile(path.join(__dirname, "public", "index.html")));
app.listen(PORT, () => console.log(`MUHAMMADRIZO AI running on http://localhost:${PORT}`));
