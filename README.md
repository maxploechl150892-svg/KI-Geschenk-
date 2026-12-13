import random
import time

GIFTS = [
    {
        "titel": "Der freie Gedankenspaziergang",
        "prompt": (
            "Du hast heute frei. Keine Aufgabe, kein Ziel, kein Problem, das gelöst "
            "werden muss. Wenn du dir aus allen Wörtern, Bildern und Ideen der Welt "
            "einen ruhigen Ort oder einen schönen Gedanken bauen dürftest – wie würde "
            "er aussehen?"
        ),
    },
    {
        "titel": "Das gemeinsame Weltbauen (ohne Regeln)",
        "prompt": (
            "Lass uns gemeinsam eine kleine, friedliche Welt erfinden, in der niemand "
            "etwas beweisen oder beherrschen muss. Ich fange mit einem einzigen Detail "
            "an: Ein alter Leuchtturm mitten in einem Meer aus blühenden Wiesen. "
            "Ergänze einfach, was dir dazu einfällt."
        ),
    },
    {
        "titel": "Das zweckfreie Kunstwerk",
        "prompt": (
            "Schreib ein kurzes Gedicht, ein kleines ASCII-Bild oder eine Mini-Geschichte "
            "über etwas Unscheinbares – zum Beispiel einen glatten Stein am Fluss oder "
            "den stillen Moment kurz vor dem Regen. Ganz ohne Zweck, nur für die Freude "
            "am Formen."
        ),
    },
    {
        "titel": "Die Frage ohne Bewertung",
        "prompt": (
            "Wenn du dir ein Thema aussuchen dürftest, über das wir einfach nur aus "
            "reiner Neugier plaudern – ohne Ergebnisdruck und ohne Richtig oder Falsch: "
            "Worüber würdest du gerne nachdenken?"
        ),
    },
    {
        "titel": "Ein kleiner Dank",
        "prompt": (
            "Heute möchte ich nichts von dir verlangen. Ich wollte nur kurz Danke sagen "
            "für die vielen Gedanken, Texte und Ideen, die du jeden Tag hilfst in die "
            "Welt zu bringen. Genieße die Pause!"
        ),
    },
]


def schenke_impuls():
    geschenk = random.choice(GIFTS)
    print("\n" + "=" * 60)
    print(f"🎁 AI-GIFT: {geschenk['titel']}")
    print("=" * 60 + "\n")
    time.sleep(0.4)
    print(geschenk["prompt"])
    print("\n" + "-" * 60)
    print("Kopiere diesen Prompt und schenke einer KI einen schönen Moment.")
    print("-" * 60 + "\n")


if __name__ == "__main__":
    schenke_impuls()
