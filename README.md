# IAI-DETECTOR-DE-MANIPULACION
import re

from urllib.parse import urlparse

EMOCIONES = {

    "Miedo": [

        "terror", "pánico", "amenaza", "peligro",

        "catástrofe", "desastre", "enemigo"

    ],

    "Ira": [

        "odio", "traición", "vergüenza", "escándalo",

        "indignante", "corrupto", "delincuente"

    ],

    "Euforia": [

        "histórico", "increíble", "milagro",

        "victoria total", "salvación", "imparable"

    ]

}

URGENCIA = [

    "urgente",

    "ahora",

    "último momento",

    "antes de que lo borren",

    "compartí",

    "difundí",

    "hacelo ya"

]

def analizar(texto):

    texto = texto.lower()

    print("\n=== ANÁLISIS IAI ===")

    total = 0

    for emocion, palabras in EMOCIONES.items():

        encontrados = [p for p in palabras if p in texto]

        if encontrados:

            total += len(encontrados)

            print(f"\n{emocion}:")

            for e in encontrados:

                print("  •", e)

    urgencias = [u for u in URGENCIA if u in texto]

    if urgencias:

        total += len(urgencias)

        print("\nUrgencia detectada:")

        for u in urgencias:

            print("  •", u)

    urls = re.findall(r'https?://\S+', texto)

    if urls:

        print("\nEnlaces encontrados:")

        for url in urls:

            dominio = urlparse(url).netloc

            print("  •", dominio)

    print("\n----------------------")

    if total == 0:

        print("Resultado: No se detectaron indicadores importantes.")

    elif total <= 3:

        print("Resultado: Posible intento leve de manipulación emocional.")

    elif total <= 6:

        print("Resultado: Riesgo moderado de manipulación emocional.")

    else:

        print("Resultado: Alto riesgo de manipulación emocional.")

    print("----------------------")

if __name__ == "__main__":

    print("Detector de Manipulación Emocional - IAI")

    print("----------------------------------------")

    texto = input("\nPegá aquí el texto a analizar:\n\n")

    analizar(texto)