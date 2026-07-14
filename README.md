# 🎬 Legendary Funicular (AI Script & Visual Prompt Organizer)

`legendary-funicular` is an open-source, lightweight developer utility designed to streamline the pipeline between raw video scripts, AI-generated visual prompts, and structured storyboards. 

Built with **accessibility (a11y)** and ease-of-use in mind, this tool helps creators, developers, and educators structure documentary-style narratives and generate optimized image-generation prompts (for Midjourney, Stable Diffusion, etc.) in a clean, accessible markdown format.

---

## 🚀 Features

*   **Script-to-Prompt Mapping:** Organize complex, multi-scene video scripts alongside their corresponding visual prompts.
*   **Accessibility First (a11y):** Screen-reader-friendly markdown templates and semantic structures for digital storyboards.
*   **Prompt Optimization:** Built-in templates to format highly detailed visual descriptions for generative AI tools.
*   **Lightweight & Portable:** Run locally with simple markdown configurations—no complex databases required.

---

## 🛠️ How It Works

This repository provides a structured directory to organize your creative assets:

```text
├── templates/
│   ├── documentary_template.md  # Structured template for historical/scientific scripts
│   └── faceless_video_flow.md   # Quick-tempo script format for short-form content
├── scripts/
│   └── sample_script.md         # A completed sample script with visual prompts
└── README.md

Quick Start Example
To structure a scene, format your markdown inside the template like this:
### Scene 1: The Golden Age
*   **Narration (Voiceover):** "In the early 1920s, technology took a massive leap forward..."
*   **Visual Prompt (AI-Ready):** `/imagine prompt: A cinematic, high-contrast, historical 1920s laboratory, warm lighting, sepia tone, 8k resolution, highly detailed --ar 16:9`
📈 Future Roadmap
[ ] Automated JSON parser to export visual prompts to external rendering APIs.
[ ] Web-based UI with full keyboard navigation and screen-reader optimizations.
[ ] Integration with open-source LLM APIs for automated prompt enhancement.
🤝 Contributing
Contributions are what make the open-source community such an amazing place! If you have suggestions for templates, accessibility improvements, or prompt structures:
Fork the Project
Create your Feature Branch (git checkout -b feature/AmazingFeature)
Commit your Changes (git commit -m 'Add some AmazingFeature')
Push to the Branch (git push origin feature/AmazingFeature)
Open a Pull Request
📄 License
Distributed under the MIT License. See LICENSE for more information.
