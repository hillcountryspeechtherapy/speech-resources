# Hill Country Speech Therapy

Upload the contents of this package into the root of speech-resources, not the enclosing folder or ZIP. Keep paths intact. GitHub Pages: main / (root).

To add a game: upload its HTML under games/<category>/, then append a new object to games.json with a unique id, title, description, ages, categories (array of category IDs), path (relative to repository root), art (teddy or detective), and color. Use the existing objects as examples. Do not delete existing entries. Empty categories appear automatically and need no empty folders.

Category IDs: receptive-language, expressive-language, articulation, phonology, aac, feeding-dysphagia, pragmatics, fluency, printables, clinical-guides.

No patient identifiers. Homepage loads the JSON over HTTP(S); local file opening uses a built-in two-game fallback.
