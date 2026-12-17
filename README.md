<p align="center">
  <img src="./overview.svg" width="100%" alt="Hi, I'm Shiva Reddy Marri. I build AI applications with retrieval-augmented generation, computer vision and backend systems." />
</p>

<p align="center">
  <strong>M.S. Computer Science · Arizona State University · May 2027</strong><br>
  Tempe, Arizona · Open to full-time AI/ML and software engineering roles in 2027
</p>

<p align="center">
  <a href="https://shivareddy8693.github.io/veriq/"><strong>Try Veriq</strong></a> &nbsp; · &nbsp;
  <a href="https://shivareddy8693.github.io/oopu/"><strong>Try Oopu</strong></a> &nbsp; · &nbsp;
  <a href="#tools-i-use">Tech stack</a> &nbsp; · &nbsp;
  <a href="https://github.com/shivareddy8693?tab=repositories">All repositories</a>
</p>

## `whoami`

I build AI applications where people can check the model’s work. In **Veriq**, a reviewer can trace a flagged charge to a receipt and a policy clause. In **Oopu**, someone doing a squat can see the knee angle that drives the rep counter.

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/shivareddy8693/veriq">Veriq</a></h3>
<strong>Evidence-Grounded Financial Reconciliation &amp; Policy Investigation</strong>
<br><br>
<a href="https://shivareddy8693.github.io/veriq/"><img width="100%" src="https://raw.githubusercontent.com/shivareddy8693/veriq/main/docs/queue.png" alt="Veriq showing a $248 charge beside a $218 receipt and the relevant policy evidence"></a>
<br><br>
I combined deterministic checks with MiniLM and FAISS retrieval. The local app validates Qwen-generated review notes and falls back to a template when a check fails.
<br><br>
<strong>30/30</strong> synthetic transactions matched the expected findings. The target policy clause ranked in the top three for <strong>10/10</strong> labeled queries.
<br><br>
<a href="https://shivareddy8693.github.io/veriq/">Live demo</a> · <a href="https://github.com/shivareddy8693/veriq">Code</a> · <a href="https://github.com/shivareddy8693/veriq/blob/main/evals/results.json">Results</a> · <a href="https://shivareddy8693.github.io/veriq/demo.mp4">Video</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/shivareddy8693/oopu">Oopu</a></h3>
<strong>Real-Time Computer Vision Fitness Coach</strong>
<br><br>
<a href="https://shivareddy8693.github.io/oopu/"><img width="100%" src="https://raw.githubusercontent.com/shivareddy8693/oopu/main/docs/live.png" alt="Oopu simulated squat with a highlighted knee angle and a running rep count"></a>
<br><br>
I used MediaPipe to estimate joint positions in the browser. Separate state machines count squats and bicep curls while camera frames stay on the device.
<br><br>
<strong>12/12</strong> synthetic sessions matched the expected rep count. A separate <a href="https://github.com/shivareddy8693/oopu/blob/main/evaluation/inference.json">repeated-image benchmark</a> measured a median <strong>22 FPS</strong> in Chrome on an Apple M4 Pro.
<br><br>
<a href="https://shivareddy8693.github.io/oopu/">Live demo</a> · <a href="https://github.com/shivareddy8693/oopu">Code</a> · <a href="https://github.com/shivareddy8693/oopu/blob/main/evaluation/results.json">Results</a> · <a href="https://shivareddy8693.github.io/oopu/demo.mp4">Video</a>
</td>
</tr>
</table>

### What I learned from two failure cases

- **A correct citation can still leave out a key fact.** One Veriq note cited the right clauses but missed two rejected approvals. I added a [regression test](https://github.com/shivareddy8693/veriq/blob/main/tests/test_app.py) and a validation rule that blocks incomplete notes.
- **A missing landmark can break a repetition.** Oopu [resets an unfinished rep](https://github.com/shivareddy8693/oopu/blob/main/frontend/src/counter.ts) after a tracking gap longer than 500 ms. The counter recorded zero false reps in seven synthetic sessions where no rep should count.

## Tools I use

| Area | Technologies |
| --- | --- |
| AI and retrieval | `PyTorch` `scikit-learn` `MiniLM` `FAISS` `ONNX Runtime` `Qwen` |
| Computer vision | `MediaPipe` `WebAssembly` `YOLOv3` `SORT` |
| Languages | `Python` `TypeScript` `JavaScript` `C++` `SQL` `Scala` |
| Applications | `FastAPI` `Streamlit` `React` `Three.js` `Vite` |
| Data and storage | `NumPy` `pandas` `SQLite` `PostgreSQL` `Spark` `Neo4j` `RocksDB` |
| Testing and delivery | `pytest` `Vitest` `Git` `GitHub Actions` `Docker` |

## More work

| Project | My work and team contributions |
| --- | --- |
| [MovieLens Recommender](https://github.com/shivareddy8693/slt-recommender) | Co-authored a matrix factorization study on 100,000 ratings. We evaluated 12 configurations and reduced test RMSE by **18.8%** against the global-mean baseline on the [documented split](https://github.com/shivareddy8693/slt-recommender/tree/main/results). |
| [Kinex Studio](https://github.com/shivareddy8693/kinex) | Improved the interface, model import and export, and AI fallbacks for a collaborative 3D editor built at SunHacks 9.0. My [merged PR in the fork](https://github.com/shivareddy8693/kinex/pull/1) documents 83 passing tests. |
| [BidGuard](https://github.com/shivareddy8693/bidguard) | Worked on a team auction prototype combining four AI agents, human dispute review and Solana devnet escrow. |
| [Supply Chain Provenance](https://github.com/shivareddy8693/cse540-smart-contract-project) | Collaborated on an ASU project tracking custody transfers with Solidity. The team documented eight tests for valid and unauthorized operations. |

## Education

**Arizona State University** · M.S. in Computer Science · Tempe, Arizona · Expected May 2027  
**C. V. Raman Global University** · B.Tech. in Computer Science and Engineering (AI & ML) · India · 2024

<p align="center">
  <a href="https://github.com/shivareddy8693?tab=repositories">Explore my repositories</a> &nbsp; · &nbsp;
  <a href="https://github.com/shivareddy8693/slt-recommender/blob/main/report/Final_MovieLens_Project_Report.pdf">Read the MovieLens report</a>
</p>
