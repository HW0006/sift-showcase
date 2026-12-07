# sift — fast search for documents / 快速文件搜尋

**A search engine I built from scratch: it finds the right documents among 100,000, in English and Chinese, usually in well under a millisecond.**

**我從零自己寫的搜尋引擎：在 10 萬份中英文文件裡找出要的那幾份，一般搜尋不到一毫秒。**

**Author:** Han Yu (Heidi) Wang · **Date:** 2026-12-07 · **License:** All rights reserved
Built by Heidi in partnership with Claude. This page is a summary; the code is in a private repository.
本頁是摘要；程式碼放在私人儲存庫。

## What it is / 這是什麼

A search tool, like the search box on a job website. You type what you're looking for, such as "a nurse who knows Python, but not Java", and it finds the matching documents out of 100,000 in the blink of an eye, in English or Chinese. Hiring software and big search engines are built on top of tools like this.

一個搜尋工具，就像求職網站上的搜尋框。你打下想找的，例如「會 Python、但不會 Java 的護理師」，它一眨眼就從 10 萬份文件裡找出符合的那幾份，中英文都可以。招聘軟體和大型搜尋引擎，都是蓋在這種工具上面的。

**Picture it / 想像一下:** the index at the back of a textbook. You don't read 600 pages to find "insulin"; you flip to the back and get *pages 12, 48, 213*.
就像課本最後面的索引：找「胰島素」不用翻 600 頁，翻到最後就知道在第 12、48、213 頁。

## What it can do / 能做什麼

- Search English and Chinese in the same document (`護理師 OR nurse`) / 同一份文件中英文都能搜
- AND, OR, NOT, exact phrases, parentheses / 且、或、排除、完整片語、括號
- Ranks results with BM25, the same formula Lucene uses / 用 BM25 排序（跟 Lucene 同公式）
- Highlights matches: `Registered [Nurse] with [BSN]` / 標示命中的關鍵字
- Builds on several CPU cores at once / 多核心同時建索引
- Saves safely: a crash mid-save can't damage the old file, and a damaged file is detected / 安全存檔：存到一半當機不會弄壞舊檔，壞檔會被偵測出來

## Results / 結果

100,000 documents × 150 words (86.5 MB of text), 2-core machine:
10 萬份文件 × 150 字，2 核心機器：

| | |
|---|---|
| Find docs with two words / 找同時有兩個詞的文件 | **66 µs** (median) |
| Same search with no index / 沒有索引的同一個搜尋 | 20.7 ms → index is **≈540× faster** |
| Index size / 索引大小 | 2.87 bytes per word, about half the size of the text |
| Build time / 建索引時間 | 4.2 s on 2 cores |

**Correctness / 正確性:** checked against a slow, obviously correct scan on 12,000 random queries, and all of them matched. Every single-byte corruption of a saved file is caught. 33 automated tests.
跟「一份一份慢慢比對」的正確答案比對 12,000 個隨機查詢，全部一致；存檔任何一個位元組損壞都會被抓到；共 33 個自動測試。

## Limits / 限制

- `nurse` does not find `nurses` (no stemming) / 不會自動把複數變單數
- A single Chinese character won't find a longer word that contains it; search 2+ characters / 單一中文字找不到較長的詞，請搜兩字以上
- No number filters like "3+ years" / 不能做「3 年以上」這種數字條件
- Whole index lives in memory: good for hundreds of thousands of docs, not billions / 整個索引放在記憶體
- Benchmarks use synthetic text; real data will differ / 測試資料是合成的
- A building block, not a finished hiring product: no access control or fairness review / 是基礎元件，不是完整的招聘產品
