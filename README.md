[![Abdelrahmene Tabouchi, Artificial Intelligence student](assets/abdelrahmene.jpg)](https://abdelrahmene-tabouchi.vercel.app/)

<p align="center">
  <a href="https://abdelrahmene-tabouchi.vercel.app/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://abdelrahmene-tabouchi.vercel.app/CV.pdf"><strong>CV (PDF)</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/abdelrahmene-tabouchi/"><strong>LinkedIn</strong></a>
</p>

I study artificial intelligence at **Badji Mokhtar University** in Annaba, Algeria, and expect to graduate in 2027. I’m looking for an **AI internship** or a **junior engineering role**.

I turn my experiments into interactive demos. You can change one letter in an abstract, add noise to a photo, or race my AI driver.

## Selected projects

[![NeuroMed AI · Biomedical named entity recognition](assets/neuromed.jpg)](https://neuromed-ai-sigma.vercel.app/)

I built **NeuroMed AI** to compare how BiLSTM-CRF, BioLinkBERT and PubMedBERT identify chemicals and diseases in English abstracts. PubMedBERT reached [**83.37% micro F1** on my BC5CDR test split](https://github.com/ABDELARAHMENE-TABOUCHI/neuromed-ai/blob/main/notebooks/3.PubMedBERT_finale.ipynb).

<details>
<summary>Try a one-letter edit that changes a prediction</summary>

Paste this synthetic paragraph into [Analysis Studio](https://neuromed-ai-sigma.vercel.app/#analysis) and select **Analyze all models**.

> Aspirin and ibuprofen were studied in patients with rheumatoid arthritis. Metformin was evaluated in patients with type 2 diabetes. Cisplatin exposure was associated with nephrotoxicity and hearing loss.

Change `Aspirin` to `Aspiri` and run it again. In my test, BiLSTM-CRF and BioLinkBERT still tagged the edited word as a chemical. PubMedBERT dropped the label. With only the first sentence as input, all three tagged `Aspiri` as a chemical.

</details>

[Open NeuroMed](https://neuromed-ai-sigma.vercel.app/) · [Source code](https://github.com/ABDELARAHMENE-TABOUCHI/neuromed-ai)<br>
`PyTorch` `ONNX Runtime` `FastAPI`

[![EmotiVision AI · Facial expression classification](assets/emotivision.jpg)](https://emotivision-abdelrahmene-tabouchi.vercel.app/)

I trained a convolutional network to classify seven facial expressions. **EmotiVision AI** runs it directly in your browser. It reached [**67.57% accuracy** on 3,589 FER2013 PrivateTest images](https://github.com/ABDELARAHMENE-TABOUCHI/emotivision-ai/blob/main/TP_final.ipynb).

Try the **Happy** sample in the Studio. Of the six variations I tested, only noise changed the prediction from Happy to Sad. Use Grad-CAM to see which regions contributed to the prediction.

[Open Studio](https://emotivision-abdelrahmene-tabouchi.vercel.app/#studio) · [Source code](https://github.com/ABDELARAHMENE-TABOUCHI/emotivision-ai)<br>
`Keras` `TensorFlow.js` `MediaPipe`

[![Circuit IA · Racing line optimization with a genetic algorithm](assets/circuit.jpg)](https://abdelrahmene-tabouchi.vercel.app/#laboratoire)

My interest in Formula 1 made its way into my portfolio. In **Circuit IA**, a genetic algorithm evolves 26 racing lines over 30 generations. Train the driver, watch its fastest lap, then try to beat it.

[Race the driver](https://abdelrahmene-tabouchi.vercel.app/#laboratoire) · [Source code](https://github.com/ABDELARAHMENE-TABOUCHI/portfolio) · [Genetic algorithm](https://github.com/ABDELARAHMENE-TABOUCHI/portfolio/blob/main/app/racing.mjs)<br>
`Next.js` `TypeScript` `Three.js`
