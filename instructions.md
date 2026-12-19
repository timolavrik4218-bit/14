# Проект - початок (установка базових налаштувань)
1) ```django-admin startproject beginnerproject```

# Додаємо новий додаток (весь функціонал веб-додатку)
2) ```python manage.py startapp project```

3) Встановити settings.py (додати створений startapp додаток) 
та додати urls у основній папці проекту + створити urls.py в новому додатку!

# Тестування додатку
=> ```python manage.py runserver```


=====================
УРОК 2 -- Django ORM ( база даних <БД> )

1) У models.py створеного додатку (у попередньому уроці -- крок 2)
створюємо клас (модель для Django ORM)

2) У admin.py того ж додатку -> реєструємо створений клас
```admin.site.register(TodoItem)```

3) Зберігаємо зміни моделі через команди
```python manage.py makemigrations```
```python manage.py migrate```

# Застосування БД 
1. Підключити модель (.models) до файлу views.py
```from .models import TodoItem```
Після цього робимо новий ендпоінт, сторінку.

2. Для доступу до БД створюємо супер-користувача (адміна)
```python manage.py createsuperuser```


