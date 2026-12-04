# Knowledge Build

A collection of knowledge-exchange tech talks, slides, and demos created by me and collaborators.

## Repository layout

```text
knowledge-build/
├── README.md
├── talks/
│   └── YYYY-MM-DD-topic-slug/
│       ├── README.md
│       ├── slides.pptx
│       ├── slides.pdf
│       └── demo.html
└── templates/
```

Every talk lives in its own folder under `talks/`, named `YYYY-MM-DD-topic-slug`. A talk folder can contain any of `slides.pptx`, `slides.pdf`, `demo.html` and a short `README.md` (summary, key takeaways, links). Start from `templates/talk-README.md`.

## Talks

| Date | Topic | Speaker | Slides | Demo |
| ---- | ----- | ------- | ------ | ---- |
| 2026-12-04 | [Do We Still Need SBOMs in the Age of AI?](talks/2026-12-04-sbom-in-the-age-of-ai/) | Shreeya S Kumari | [slides.pptx](talks/2026-12-04-sbom-in-the-age-of-ai/slides.pptx) | – |

## Contributing

1. Create a branch: `git checkout -b add-talk-<topic-slug>`
2. Add or update a talk folder under `talks/` (copy `templates/talk-README.md` into it as `README.md`)
3. Add a row to the talks table above
4. Commit: `git commit -m "Add talk: <topic>"`
5. Push the branch: `git push -u origin add-talk-<topic-slug>`
6. Open a pull request and merge once reviewed

Please keep content public-safe: no confidential, proprietary, or employer-internal information, and no credentials or personal data.
