"""
Análisis con Machine Learning de la matriz genómica (mobem) de GDSC.

Tarea: clasificar el tipo de cáncer (vejiga, mama, colorrectal, linfoma)
a partir de mutaciones génicas y MSI de cada línea celular.

Uso:
    python analisis_ml_gdsc.py --carpeta ruta/a/los/csv
Requisitos: pip install pandas numpy scikit-learn matplotlib
"""
import argparse
import glob
import os

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import ConfusionMatrixDisplay, classification_report
from sklearn.model_selection import StratifiedKFold, cross_val_predict, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

SEMILLA = 42


def cargar_datos(carpeta):
    """Lee todos los GF_*_mobem.csv y los une en una sola tabla."""
    archivos = sorted(glob.glob(os.path.join(carpeta, "GF_*_mobem.csv")))
    # La tabla PANCAN junta todos los tipos de cáncer: se excluye para no duplicar muestras
    archivos = [a for a in archivos if "PANCAN" not in os.path.basename(a)]
    if not archivos:
        raise FileNotFoundError("No se encontraron archivos GF_*_mobem.csv")
    tablas = []
    for a in archivos:
        d = pd.read_csv(a)
        d["CANCER"] = os.path.basename(a).split("_")[1]  # BLCA, BRCA, ...
        tablas.append(d)
    return pd.concat(tablas, ignore_index=True)


def preparar_variables(df):
    """
    Usa solo mutaciones (*_mut) y MSI.
    Se excluyen las columnas de número de copias (cna): sus nombres incluyen
    el tipo de cáncer (p. ej. 'cnaBLCA5'), lo que filtraría la respuesta.
    Los genes no incluidos en el panel de un cáncer se imputan con 0.
    """
    cols_mut = [c for c in df.columns if c.endswith("_mut")]
    X = df[cols_mut + ["MSI_FACTOR"]].fillna(0).astype(float)
    y = df["CANCER"]
    return X, y


def evaluar_modelos(X, y):
    """Validación cruzada estratificada con dos modelos."""
    n_splits = min(5, y.value_counts().min())
    cv = StratifiedKFold(n_splits=n_splits, shuffle=True, random_state=SEMILLA)
    modelos = {
        "Random Forest": RandomForestClassifier(
            n_estimators=500, class_weight="balanced", random_state=SEMILLA
        ),
        "Regresión logística": make_pipeline(
            StandardScaler(),
            LogisticRegression(max_iter=2000, class_weight="balanced"),
        ),
    }
    resultados = {}
    for nombre, m in modelos.items():
        acc = cross_val_score(m, X, y, cv=cv, scoring="balanced_accuracy")
        resultados[nombre] = acc
        print(f"{nombre:22s} exactitud balanceada: {acc.mean():.3f} ± {acc.std():.3f}")
    return modelos, cv, resultados


def reporte_final(modelo, X, y, cv, salida):
    """Matriz de confusión, reporte por clase e importancia de genes."""
    pred = cross_val_predict(modelo, X, y, cv=cv)
    print("\nReporte por clase (validación cruzada):")
    print(classification_report(y, pred, zero_division=0))

    fig, ax = plt.subplots(figsize=(6, 5))
    ConfusionMatrixDisplay.from_predictions(y, pred, ax=ax, cmap="Blues")
    ax.set_title("Matriz de confusión")
    fig.tight_layout()
    fig.savefig(os.path.join(salida, "matriz_confusion.png"), dpi=150)
    plt.close(fig)

    modelo.fit(X, y)
    imp = (
        pd.Series(modelo.feature_importances_, index=X.columns)
        .sort_values(ascending=False)
        .head(15)
    )
    imp.to_csv(os.path.join(salida, "importancia_genes.csv"), header=["importancia"])
    print("Top 15 variables más informativas:")
    print(imp.round(4).to_string())

    fig, ax = plt.subplots(figsize=(7, 5))
    imp[::-1].plot.barh(ax=ax, color="#3b7dd8")
    ax.set_xlabel("Importancia (Random Forest)")
    ax.set_title("Genes más discriminantes entre tipos de cáncer")
    fig.tight_layout()
    fig.savefig(os.path.join(salida, "importancia_genes.png"), dpi=150)
    plt.close(fig)


def main():
    p = argparse.ArgumentParser()
    p.add_argument("--carpeta", default=".", help="Carpeta con los CSV")
    p.add_argument("--salida", default="resultados", help="Carpeta de resultados")
    a, _ = p.parse_known_args()  # ignora los argumentos internos de Jupyter/Spyder
    os.makedirs(a.salida, exist_ok=True)

    df = cargar_datos(a.carpeta)
    print(f"Líneas celulares: {len(df)}\n{df['CANCER'].value_counts().to_string()}\n")

    X, y = preparar_variables(df)
    print(f"Variables usadas: {X.shape[1]}\n")

    modelos, cv, _ = evaluar_modelos(X, y)
    reporte_final(modelos["Random Forest"], X, y, cv, a.salida)
    print(f"\nResultados guardados en: {a.salida}/")


if __name__ == "__main__":
    main()
