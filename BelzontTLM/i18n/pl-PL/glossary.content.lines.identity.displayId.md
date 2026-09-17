---
key: K45::XTM.vuio[glossary.content.lines.identity.displayId]
---
**Identyfikator wyświetlany**, w niektórych kontrolkach nazywany też akronimem linii lub identyfikatorem trasy, to opcjonalny tekst pokazywany zamiast wewnętrznego numeru trasy.

Wybierz identyfikator na karcie listy XTM, aby edytować akronim i numer wewnętrzny. Akronim można też edytować w sekcji **Dane linii** wybranej trasy. Wyczyść tę opcję, aby wygenerowane nazwy i tarcze XTM wróciły do numeru wewnętrznego.

![Edytor identyfikatorów otwarty na karcie linii, z polami akronimu i numeru wewnętrznego](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Pierwszeństwo

Nazwa trasy niestandardowa pozostaje niezależna i nie jest zastępowana przez identyfikator. Gdy gra generuje nazwę trasy, jako znacznik numeru używany jest niepusty identyfikator; w przeciwnym razie używany jest numer wewnętrzny.

XTM stosuje tę samą zasadę „najpierw identyfikator” dla tarcz na mapie liniowej, w raportach o obłożeniu, grupach taryfowych, grupach modeli pojazdów i szczegółach odcinków. Lista wyświetla go obok tarczy transportowej. Automatyczny wybór kolorów i sortowanie numeryczne nadal korzystają z wewnętrznego numeru trasy.

Identyfikatory powinny być krótkie. Tekst tarczy zmniejsza się, aby się zmieścić, a przechowywana wartość ma mały limit bajtów UTF-8.
