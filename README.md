# File Parse Setup

Boilerplate for reading a text file, parsing it with TypeScript and writing the result back
out. It works inside a `data/` directory copied from `example/` and ignored by git, so
`example/` keeps the tracked copy of the parser, the input and the expected output.

## Run

```bash
npm install
npm start
```

`npm start` copies `example/` into `data/` without overwriting existing files, runs `index.ts`
with ts-node, then drops the archived output again if nothing changed. `index.ts` reads
`data/input.txt`, passes the text to `parse()` in `data/parse.ts` and writes `data/output.txt`,
moving any previous output to `data/old/output_<timestamp>.txt` first. The example parser
splits the input on spaces.

`npm run watch` reruns on changes to `data/parse.ts` or `data/input.txt`, and `npm run rm`
deletes `data/` so the next start copies `example/` fresh.
