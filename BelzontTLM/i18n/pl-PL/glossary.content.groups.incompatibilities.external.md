---
key: K45::XTM.vuio[glossary.content.groups.incompatibilities.external]
---
XTM oczekuje, że dla każdej linii członkowskiej lista modeli pojazdów będzie dokładnie odpowiadać składom grupy, włączając kolejność oraz modele główne i dodatkowe. Działania wersji podstawowej lub innego moda mogą powodować konflikt przez przepisanie tej listy.

XTM okresowo sprawdza zarządzane linie i zwykle ponownie stosuje składy grupy przy niezgodności. Konflikty cen biletów są rozpatrywane osobno; ten watchdog monitoruje tylko wybór modelu.

## Próg konfliktu

**Po szesnastej wykrytej niezgodności XTM przestaje wymuszać grupę modeli pojazdów na tej pojedynczej linii.** Pierwsze piętnaście niezgodności może spowodować ponowne zastosowanie; pozostali członkowie działają normalnie.

Obecnie nie ma widocznego ostrzeżenia o konflikcie. Usuń lub wyłącz źródło sprzecznych zmian, a następnie edytuj grupę albo usuń i ponownie przypisz linię, której dotyczy problem, aby wznowić wymuszanie. Ponowne załadowanie miasta też czyści ten przejściowy stan konfliktu.
