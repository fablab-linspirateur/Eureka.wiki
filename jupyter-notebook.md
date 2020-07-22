# Jupyter notebook

## Presentation

Nous utilisons un environnement de développement Jupyter notebook.

Jupyter notebook est un logiciel développé en python, il est donc nécessaire d'installer un environnement d'exécution python.

La solution conçue se basant sur des microcontrôleurs ESP32/ESP8266, un kernel additionnel doit être ajouté pour le développement en micropython, la version de python dédiée aux microcontrôleurs.

De nombreux tutos et articles de blogs décrivent l'installation des divers éléments de cette configuration. Nous vous en proposons un résumé ci-dessous.

## Installation

1. installer python3
```
sudo apt install python3
```
2. créer un répertoire pour le projet
```
mkdir JupyterNotebook
cd JupyterNotebook
```
3. (optionnel) créer un environnement virtuel python
```
python3 -m venv jupyter-env
source jupyter-env/bin/activate
```
4. installer jupyterlab et notebook
```
pip install jupyterlab notebook
```
5. télécharger le kernel micropython
```
git clone https://github.com/goatchurchprime/jupyter_micropython_kernel.git
```
6. installer le kernel micropython
```
pip install -e jupyter_micropython_kernel/
python -m jupyter_micropython_kernel.install
jupyter kernelspec list
```
Le kernel micropython doit être présent dans la liste des kernels.

## Lancement

Dans le répertoire du projet:
```
source jupyter-env/bin/activate
jupyter lab
```