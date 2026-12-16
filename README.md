![GenomicFlow · Protein Viewer for Colab](./cover.jpg)

# Protein Viewer

Explore a protein structure in Google Colab. Color residue groups, rotate the model and save a PNG from the angle you choose.

[**Open in Colab ↗**](https://colab.research.google.com/github/GenomicFlow/protein-viewer/blob/main/ProteinViewer.ipynb) · [View the notebook](./ProteinViewer.ipynb) · [Dependencies](./requirements.txt)

## First look

1. Open the notebook in Colab. If GitHub access is restricted, download the notebook and use **File → Upload notebook** in Colab.
2. Run the three code cells in order. The default example is [human hemoglobin alpha, P69905](https://www.uniprot.org/uniprotkb/P69905/entry). To use your own coordinates, switch the source to **PDB** before running the final cell.
3. Enter a range such as `10-20` in the first row and select **Update view**. Rotate the model, then select **Save PNG** to capture the current angle.

The viewer uses the first model and the residue numbers in its coordinate file. A missing number can reflect a gap. When groups overlap, the last matching group sets the color.

## What gets saved

| Control | Result |
| --- | --- |
| **Save PNG** | An image at the viewer’s current size and orientation |
| **Download ZIP** | A model, an interactive HTML view, a PyMOL script, matched residues, settings and a short guide |

The HTML and PyMOL exports start with their own camera angles. The HTML view needs internet access to load 3Dmol.js. After editing a selection, choose **Update view** to refresh the export.

If an older export stops at `cmd.read_pdb`, open the current notebook in a fresh session and regenerate the ZIP. The updated script loads the embedded coordinates with `cmd.read_pdbstr`.

## Data and scope

AlphaFold mode sends the identifier to [AlphaFold DB](https://alphafold.ebi.ac.uk/). File mode uploads your coordinates to the Colab runtime. Only use files you can share with that service. The ZIP includes coordinates, group names and source metadata. Review it before sharing.

This notebook displays existing structures. A predicted model may differ from an experimental structure. The cover is an artistic illustration.

## Checks and credits

The notebook passed format and Python syntax checks. Offline checks with synthetic coordinates exercised the two input paths, selection handling and the six files in the exported ZIP. A live download of the P69905 model from AlphaFold DB succeeded. PyMOL rendered the exported scripts for both the synthetic example and the downloaded model. The interactive widgets have yet to be tested in a live Colab runtime.

GenomicFlow maintains this project. ChatGPT generated the original code and artwork and assisted with editing and checks.

Built with [Biopython](https://biopython.org/), [py3Dmol](https://pypi.org/project/py3Dmol/), [3Dmol.js](https://3dmol.org/), [Requests](https://requests.readthedocs.io/) and [ipywidgets](https://ipywidgets.readthedocs.io/). The optional script targets [PyMOL](https://pymol.org/). Credit the source of any structure you use.
