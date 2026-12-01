# Active learning tutorial: your first active learning loop

Hands-on notebook for the **HumAIne Active Learning Tutorial** (video 5.2, "Worked Example").

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HumAIne-JSI/HumAL/blob/frontend-rok/tutorial/active_learning_hands_on.ipynb)

In about 30–45 minutes you will:

1. build a pool-based active learning loop from scratch with scikit-learn,
2. compare query strategies (random, least confidence, margin, entropy),
3. measure label efficiency with learning curves, time-to-target (TTT) and the area under the learning curve (AULC),
4. see what happens when the human annotator gets tired and starts making mistakes.

The notebook uses the handwritten digits dataset that ships with scikit-learn, so nothing is downloaded. It runs in about 30 seconds on a laptop.

## Run it

**In the browser:** click *Open in Colab* above. Nothing to install.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook active_learning_hands_on.ipynb
```

Requires Python 3.10+ with numpy 2, scikit-learn and matplotlib (see `requirements.txt`).

## Related

- Browser demo, a model learning to tell green from blue: https://humaine-jsi.github.io/simple-al-demo/
- HumAL, the HumAIne Active Learning library with REST API and labelling UI: this repository

HumAIne has received funding from the European Union's Horizon Europe programme under grant agreement No 101120218.
