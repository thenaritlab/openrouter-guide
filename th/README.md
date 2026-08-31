[🏠 หน้าแรก](../README.md) · 🇹🇭 **ภาษาไทย** · [🇺🇸 English](../en/README.md)

# 📚 คู่มือ OpenRouter — สารบัญ (ภาษาไทย)

เรียนรู้ OpenRouter ตั้งแต่เรียก API ครั้งแรกจนถึงการทำ routing ระดับใช้งานจริง อ่านเรียงตามบท หรือกระโดดไปบทที่ต้องการได้เลย

**ระดับความยาก:** 🟢 พื้นฐาน · 🟡 กลาง · 🔴 ขั้นสูง

| # | บท | สิ่งที่จะได้เรียนรู้ | ระดับ | เวลา |
|---|----|----------------------|-------|------|
| 01 | [OpenRouter คืออะไร](01-what-is-openrouter.md) | ที่มา ปัญหาที่มันแก้ วิธีการทำงานของ routing โมเดลราคา และเมื่อไหร่ที่(ไม่)ควรใช้ | 🟢 | 10 นาที |
| 02 | [เริ่มต้นใช้งาน](02-getting-started.md) | สมัคร สร้าง API key เติมเครดิต เรียกครั้งแรกด้วย curl / Python / Node.js ดู usage และค่าใช้จ่าย | 🟢 | 15 นาที |
| 03 | [แนวคิดหลัก](03-core-concepts.md) | รูปแบบชื่อโมเดล catalog context window ราคาต่อ token provider routing fallback rate limit ความเป็นส่วนตัว headers | 🟢 | 20 นาที |
| 04 | [การใช้ API](04-api-usage.md) | Chat completions, streaming, system prompt, tool calling, JSON output, vision, parameters, การจัดการ error | 🟡 | 30 นาที |
| 05 | [ขั้นสูง](05-advanced.md) | กลยุทธ์ routing การลดต้นทุน caching observability การเชื่อมกับ framework รูปแบบ proxy และความปลอดภัย | 🔴 | 35 นาที |
| 06 | [Top 5 Use Cases](06-top-5-use-cases.md) | 5 กรณีใช้งานจริงในการทำงาน พร้อม architecture โค้ด ผลลัพธ์ที่คาดหวัง และประมาณการค่าใช้จ่าย | 🟡 | 30 นาที |
| 07 | [เปรียบเทียบกับทางเลือกอื่น](07-comparison.md) | OpenRouter vs API ตรงจากผู้ให้บริการ, LiteLLM, Portkey, Together AI, Groq, AWS Bedrock, Azure AI Foundry + คู่มือตัดสินใจ | 🟡 | 15 นาที |
| 08 | [Labs](08-labs.md) | สารบัญ Lab ลงมือทำ 8 บท สิ่งที่ต้องเตรียม และวิธีรัน | 🟢→🔴 | — |
| 09 | [FAQ และการแก้ปัญหา](09-faq-troubleshooting.md) | error ที่พบบ่อย (401 / 402 / 429 / model not found) ความหน่วง ค่าใช้จ่ายบานปลาย คำถามด้านความเป็นส่วนตัว | 🟢 | 10 นาที |

## 🧪 ภาพรวม Labs

| Lab | หัวข้อ | ระดับ | โค้ด |
|-----|--------|-------|------|
| 01 | เรียก API ครั้งแรก (curl + Python) | 🟢 | [labs/lab01-first-call](../labs/lab01-first-call/) |
| 02 | สลับโมเดลด้วยโค้ดบรรทัดเดียว | 🟢 | [labs/lab02-switch-models](../labs/lab02-switch-models/) |
| 03 | Streaming responses | 🟢 | [labs/lab03-streaming](../labs/lab03-streaming/) |
| 04 | Tool / function calling | 🟡 | [labs/lab04-tool-calling](../labs/lab04-tool-calling/) |
| 05 | Structured JSON output + validation | 🟡 | [labs/lab05-structured-output](../labs/lab05-structured-output/) |
| 06 | Fallback และ provider routing | 🟡 | [labs/lab06-fallback-routing](../labs/lab06-fallback-routing/) |
| 07 | สร้าง mini chat app แบบหลายโมเดล | 🔴 | [labs/lab07-multi-model-chat](../labs/lab07-multi-model-chat/) |
| 08 | Dashboard ติดตามค่าใช้จ่าย | 🔴 | [labs/lab08-cost-dashboard](../labs/lab08-cost-dashboard/) |

## 🧭 เส้นทางการเรียนที่แนะนำ

- **แค่อยากลองใช้ (1 ชั่วโมง):** 01 → 02 → Lab 01 → Lab 02
- **สร้างแอปใช้งานจริง (1 วัน):** 01 → 04 → 05 → 06 → Labs 03–07
- **กำลังตัดสินใจว่าจะใช้ไหม (30 นาที):** 01 → 07 → 09

---

[เริ่มบทที่ 01 →](01-what-is-openrouter.md)

---
*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
