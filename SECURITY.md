# Bezpieczeństwo

## Zgłaszanie luk

Nie zakładaj publicznego issue z opisem podatności. Użyj prywatnego zgłoszenia w zakładce **Security → Report a vulnerability** w tym repozytorium. Jeśli ta opcja jest niedostępna, napisz na adres e-mail podany w [profilu GitHub](https://github.com/Mil0s7).

W zgłoszeniu podaj:

- wersję Bociana i system,
- kroki do odtworzenia,
- wpływ i, jeśli to możliwe, propozycję poprawki.

Odpowiadamy zwykle w ciągu kilku dni. Prosimy o czas na wydanie poprawki przed publicznym ujawnieniem szczegółów.

## Zakres

W zakresie są:

- aplikacja desktopowa i jej instalator,
- hub MCP (nasłuch lokalny, tokeny sesji, izolacja),
- obsługa tokenów i magazynu sekretów,
- strona projektu i logowanie.

Poza zakresem są luki w agentach CLI i usługach zewnętrznych — zgłoś je ich autorom.
