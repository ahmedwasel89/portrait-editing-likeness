# Portrait Editing & Facial Likeness (`portrait-editing-likeness`)

> **كم مرة صورت نفسك في المراية والصورة عجبتك… بس طالع فيها كأنك بتعمل إعلان للموبايل؟ 😂**
>
> How many times did you take a mirror selfie you loved… only to look like you're shooting a phone ad?

This repository ships **`portrait-editing-likeness`** as **both**:
1. A **standalone Agent Skill** (`skills/portrait-editing-likeness/SKILL.md`)
2. A **full Antigravity Plugin** (`plugin.json` + bundled `skills/`)

It works automatically with **Arabic and English** prompts!

---

## الفكرة (What It Does)

When you ask an AI agent to remove your phone from a mirror selfie or change a portrait's background, image generators often guess missing facial details (like closed/downward eyes or expressions) and subtly drift the face—making the result look like someone who only *kinda* looks like you.

This skill/plugin enforces a 4-step workflow:

1. **Inspects the source photo first** before generating anything.
2. **Pauses and asks for a clear face reference** if the face is looking down/away, blurred, shadowed, or partially blocked—instead of guessing your features.
3. **Preserves exact facial identity & real-world orientation**: combines the clear face reference with your original body, outfit, and accessories, keeps strict likeness instructions (zero beautification or smoothing), and fixes mirror left/right orientation when turning a mirror selfie into a candid third-person shot.
4. **Verifies the output before replying** for likeness drift, hand/finger artifacts, and outfit/accessory accuracy.

### بالعربي ببساطة
1. بتفحص صورتك الأول قبل ما تعدّل فيها أي حاجة.
2. لو الوش مش واضح أو أنت باصص لتحت ناحية الموبايل، **بتوقف وتطلب منك صورة تانية واضحة لوشك** بدل ما تخمّن ملامحك.
3. بتدمج ملامحك الحقيقية مع جسمك ولبسك وإكسسواراتك من الصورة الأصلية وتظبط اتجاهات اليمين والشمال عشان تبان كأن حد تاني مصورك فعلاً.
4. بتراجع النتيجة قبل ما تبعتها عشان تتأكد إن ملامحك ما اتغيرتش.

---

## هيكل المشروع (Repository Structure)

```text
portrait-editing-likeness/
├── plugin.json                              # Full Antigravity Plugin manifest
├── skills/
│   └── portrait-editing-likeness/
│       └── SKILL.md                         # Standalone Agent Skill (reused by plugin)
├── README.md
├── LICENSE
└── .gitignore
```

---

## التثبيت والاستخدام (Installation)

### الطريقة 1: كـ Skill بسيطة (Standalone Skill)

انسخ مجلد `skills/portrait-editing-likeness` إلى أحد المسارين:

- **لمشروع واحد (Workspace):**
  ```bash
  mkdir -p .agents/skills
  cp -r portrait-editing-likeness/skills/portrait-editing-likeness .agents/skills/
  ```
- **لكل المحادثات والمشاريع (Global):**
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -r portrait-editing-likeness/skills/portrait-editing-likeness ~/.gemini/config/skills/
  ```

### الطريقة 2: كـ Plugin كامل في Antigravity (Full Plugin)

#### عبر Antigravity CLI (`agy`)
```bash
git clone https://github.com/ahmedwasel89/portrait-editing-likeness.git
agy plugin validate --strict ./portrait-editing-likeness
agy plugin install ./portrait-editing-likeness
agy plugin list
```

#### أو يدوياً (Manual Plugin Install)
- **لمشروع واحد (Workspace):** ضع مجلد المستودع داخل `.agents/plugins/portrait-editing-likeness/`
- **لكل المحادثات والمشاريع (Global):** ضع مجلد المستودع داخل `~/.gemini/config/plugins/portrait-editing-likeness/`

---

## أمثلة للاستخدام (Example Prompts)

تعمل المهارة تلقائياً بمجرد طلب تعديل صورة، أو يمكنك استدعاؤها يدوياً بكتابة `/portrait-editing-likeness`:

- `غيّر الخلفية وخلّي الصورة كأن حد تاني مصورني مش سيلفي مراية`
- `Change the background to a cozy outdoor cafe and turn this mirror selfie into a natural candid photo`
- `/portrait-editing-likeness`

---

## ملاحظة خصوصية (Privacy)

هذا المستودع يحتوي على تعليمات عامة فقط ولا يحتوي على أي صور شخصية أو مفاتيح سرية أو بيانات خاصة.

---

## License

MIT License — see [LICENSE](./LICENSE).
