# INF1771 – Trabalho 3: Aprendizado de Máquina (2026.2)

**Group:** Carla Romero, Saria Kahwati, Simão Oliveira

**Report:** `Relatorio_T3_INF1771_2026.2.pdf`

## Structure

- `bank_marketing/` – Bank Marketing dataset (`bank.csv`) and Orange workflows:
  - `Bank_Marketing_Analysis.ows` – exploratory analysis, PCA and MDS
  - `Bank_Originals.ows` – classifiers with all attributes (including duration)
  - `Bank_Without_Duration.ows` – classifiers without duration (final evaluation)
  - `Bank_PCA.ows` – classifiers with principal components
- `dry_bean/` – Dry Bean dataset (`Dry_Bean_Dataset.xlsx`) and Orange workflows:
  - `dry_beans.ows` – exploratory analysis, PCA and MDS
  - `Dry_Bean_Originals.ows` – classifiers with the original features (final evaluation)
  - `Dry_Bean_PCA.ows` – classifiers with four principal components

## How to open

Open the `.ows` files in Orange Data Mining. Each workflow is in the same folder as its dataset; if the File widget does not find the data, select the dataset file in that folder.
