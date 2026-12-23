<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="vex-corpus" width="418">
  </picture>
</p>

# 2,513 labeled VEX examples.

vex-corpus gives AI tools VEX code they can search and learn from, with a topic and difficulty on each example.

<br>

<a href="https://github.com/JosephOIbrahim/vex-corpus/raw/master/output/corpus/merged_corpus.jsonl"><img src="assets/readme/download-the-dataset.svg" alt="Download the dataset" height="64"></a>

<sub>One JSONL file, about 5 MB · No setup needed to read it<br>The scripts need Python 3.11 or newer.</sub>

<br>

> [!WARNING]
> **The examples belong to their original authors.** Joy of VEX is CC BY-SA, and SideFX's documentation is © SideFX. [Check the sources](#03-reference) before you reuse or republish them.

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Use it](#01-use-it)** | Search the examples, or send them to Synapse |
| **[02 What's inside](#02-whats-inside)** | See topics, levels and sources |
| **[03 Reference](#03-reference)** | Read the docs, credits and license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 3" width="100%" height="80">

## 01 Use it

**Read it in Python**

Run this from a clone. If you downloaded only the file, use its own path.

```python
import json

with open("output/corpus/merged_corpus.jsonl", encoding="utf-8") as f:
    chunks = [json.loads(line) for line in f if line.strip()]

hits = [c for c in chunks if "pcopen" in (c.get("functions_referenced") or [])]
print(len(hits))  # 139
```

<br>

**Send it to Synapse**

[Synapse](https://github.com/JosephOIbrahim/Synapse) is the Houdini assistant this data was made for. Put both repos side by side, then preview the change:

```bash
git clone https://github.com/JosephOIbrahim/vex-corpus.git
cd vex-corpus
python scripts/sync_to_synapse.py --dry-run
```

If it looks right, run it again without `--dry-run`. It writes 14 reference pages and updates Synapse's search index.

<br>

<details>
<summary><strong>What one example looks like</strong></summary>

<br>

```json
{
  "id": "joy_of_vex_ep01_001",
  "title": "Setting Color from Normal",
  "llm_topic": "color_operations",
  "difficulty": "beginner",
  "code_blocks": [{"code": "@Cd = @N;", "is_complete": true}],
  "attributes_read": ["N"],
  "attributes_written": ["Cd"],
  "source_id": "joy-of-vex-youtube"
}
```

This is shortened. **[See every field](docs/CHUNK_SCHEMA.md)**

</details>

<img src="assets/readme/section-2.svg" alt="Section 2 of 3" width="100%" height="80">

## 02 What's inside

**2,083 of the 2,513 examples include code.** Local AI models added topics and notes to 2,079 of them, so expect some labels to be wrong.

| Level | Examples |
|:---|---:|
| **Beginner** | 257 |
| **Intermediate** | 1,989 |
| **Advanced** | 251 |
| **Expert** | 16 |

<br>

<details>
<summary><strong>See the topics</strong></summary>

<br>

| Topic | Examples |
|:---|---:|
| Math operations | 981 |
| Point clouds | 318 |
| Channel references | 169 |
| Geometry creation | 161 |
| Edges and topology | 88 |
| Color | 79 |
| Flow and visualization | 61 |
| Attributes | 55 |
| Conditional logic | 52 |
| Noise | 41 |
| Matrix transforms | 17 |
| Field analysis | 15 |
| Loops | 12 |

Fifteen smaller topics share 30 examples. The other 434 have no topic.

</details>

<img src="assets/readme/section-3.svg" alt="Section 3 of 3" width="100%" height="80">

## 03 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | The pipeline, project map, setup and tests |
| **[Fields](docs/CHUNK_SCHEMA.md)** | What every field means |
| **[Architecture](docs/ARCHITECTURE.md)** | How data moves through the pipeline |

<br>

### Sources and credits

| Source | Examples | Credit and terms |
|:---|---:|:---|
| **[Joy of VEX videos](https://www.youtube.com/playlist?list=PLTXmnikJEYnBtSfn4LwKx5vpopwrInp18)** | 1,633 | Matt Estela, recorded by Peter Arcara for SideFX. CC BY-SA |
| **[SideFX VEX reference](https://www.sidefx.com/docs/houdini/vex/)** | 605 | © SideFX. For reference indexing only |
| **[cgwiki](https://tokeru.com/cgwiki)** | 191 | Matt Estela. Check the site's terms before reuse |
| **VEX Blueprints** | 84 | Curated production patterns |

### License

**MIT for the pipeline and tools.** The examples keep the terms above. There is no license file in the repo yet.
