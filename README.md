# 📺 Group the TV Shows for a Streaming Catalogue

An unsupervised learning project that groups about 2,400 TV shows from a public streaming-catalogue snapshot, using **K-Means** and **hierarchical (Ward) clustering**. The groups are built only from numbers, with no labels and no genre tags.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/Netflix_TV_Shows_Project.ipynb)

> Replace `YOUR-USERNAME` and `YOUR-REPO` in the badge link with your own GitHub username and repository name.

## 🎯 Project goal

Imagine a catalogue team with an unsorted list of TV shows and three questions:

1. Do the shows fall into a few natural groups?
2. How many groups make sense, and what are they?
3. Can two different methods agree, and what should the team trust?

## 📂 Dataset

| Item | Detail |
|---|---|
| File | `Netflix_Data.csv` (public snapshot of a streaming catalogue) |
| Rows | 7,787 titles, of which 2,410 are TV shows |
| Used | TV shows only (2,408 after dropping 2 with no age rating) |

> ⚠️ The data lists what was **available**, not what anyone **watched**. It is not what Netflix uses internally. Netflix is only the setting.

**Five columns used to build the groups**

| Column | Meaning |
|---|---|
| `seasons` | number of seasons |
| `release_year` | year released |
| `maturity` | age level: 0 kids, 1 parental guidance, 2 teens, 3 adults |
| `n_genres` | number of genre tags |
| `n_countries` | number of countries |

Genre tags are never used to build the groups. The "Kids' TV" tag is used only afterwards, to help name them.

## 🛠️ Tools

Python · pandas · NumPy · scikit-learn (`StandardScaler`, `KMeans`, `AgglomerativeClustering`) · SciPy (`linkage`, `dendrogram`, `fcluster`) · Matplotlib · Google Colab

## 🔬 Method

1. **Prepare:** turn text columns into numbers, drop unrated shows, and scale the five columns with `StandardScaler`.
2. **K-Means:** draw the elbow chart for k = 1 to 8, choose k = 4, then profile and name each group.
3. **Hierarchical clustering:** draw a dendrogram on a sample of 40 shows, run Ward clustering on all shows, and compare it with K-Means in a cross-table.
4. **Recommendation:** check whether `n_countries` matters, and state what the groups can and cannot be used for.

All runs use `random_state=42` and `n_init=10`, so the numbers are reproducible.

## 📊 Key findings

**Scaling matters.** Without scaling, `release_year` decided the groups almost alone (group sizes 1,785 / 518 / 95 / 10).

**Four groups (k = 4)**

| Group | Shows | Average show | Name |
|---|---|---|---|
| 0 | 1,586 | 1.4 seasons, 2017, age level 2.5 | Recent grown-up series |
| 1 | 596 | age level 0.5, 58.9% Kids' TV tag | Kids' and family shows |
| 2 | 160 | 6.3 seasons, around 2010 | Long-running older series |
| 3 | 66 | 3.5 countries | Multi-country co-productions |

**Solid and fuzzy groups.** The two methods agree on the multi-country group (65 of 66 shows) and the long-running group (139 of 160). They disagree on the largest group, which hierarchical clustering splits 1,119 against 454. The elbow has no sharp corner, so k = 4 is a judgement.

**Is `n_countries` important?** Not much. Group sizes were 1,586 / 596 / 160 / 66 with it and 1,594 / 593 / 162 / 59 without it.

## ⚠️ Limitations

- The groups are a rough way to sort the catalogue, not the true categories.
- They cannot say what anyone watches or enjoys, because there is no viewing data.
- They are not the groups Netflix uses.

## ▶️ How to run

1. Open `Netflix_TV_Shows_Project.ipynb` in Google Colab (use the badge above).
2. Upload `Netflix_Data.csv` using the 📁 icon on the left.
3. Choose **Runtime → Run all**.

## 📁 Files

```
├── Netflix_TV_Shows_Project.ipynb   # the full project, all outputs visible
├── Netflix_Data.csv                 # the data
├── Project.pdf                      # the project brief
└── README.md
```
