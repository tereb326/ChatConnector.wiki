## Projekt ChatConnector miał na celu przetestowanie możliwości integracji własnego projektu z modelami sztucznej inteligencji, za pomoca API dostarczanego przez OpenAI. 

Projekt zakładał możliwości generowanie treści na bazie własnych prompt-ów. Założono możliwość generowania:

### 1. Treści tekstowych 
Do realizacji wykorzystano model "gpt-4o-mini". Funkcjonalność dostarczona jest na pierwszej z zakładek (Informacje tekstowe), a realizowana jest w 3 krokach: 
* w pierwszej kolejności musimy sformułować zapytanie do modelu (prompt)
* następnie wybieramy przycisk Wyślij
* na koniec cieszymy oko wygenerowaną odpowiedzią

![app_tekst_chat](https://github.com/user-attachments/assets/eb728e94-d272-45b7-9633-41b4b9040fee)

### 2. Obrazów
Tym razem wykorzystano model "dall-e-3". Funkcjonalność znajduje się na drugiej z zakładek (Generator obrazów), a kroki do generowania obrazu pozstają bez zmian w stosunku do treści tekstowych:
* dokonujemy opisu obrazu
* naciskamy przycisk Generuj obraz
* uzbrajamy się w cierpliwość, następnie niespiesznie przenosimy wzrok na prawą część ekranu, gdzie po chwili pojawia się "modelowa" interpretacja naszego opisu

![app_image_gen](https://github.com/user-attachments/assets/a40499e5-e458-4caa-b69c-34beb7406665)

**Do poprawnego działania wywołań należy w pliku konfiguracyjnym aplikacji (resources/app.properties) wprowadzić stosowne wpisy api.key oraz api.organisation niezbędnego do połączenia za pomoca API dostarczanego przez OpenAI.**