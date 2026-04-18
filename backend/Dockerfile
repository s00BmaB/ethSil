# Używamy lekkiej wersji Pythona 3.11
FROM python:3.11-slim

# Wyłączamy buforowanie logów (lepjej widać błędy w Dockerze)
ENV PYTHONUNBUFFERED=1

# Ustawiamy katalog roboczy
WORKDIR /app

# Kopiujemy listę bibliotek i instalujemy je
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Kopiujemy resztę kodu
COPY . .

# Odpalamy serwer (0.0.0.0 to wymóg Dockera, żeby wypuścić ruch na zewnątrz kontenera)
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
