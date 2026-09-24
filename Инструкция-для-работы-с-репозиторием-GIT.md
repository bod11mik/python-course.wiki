---

## 📌 Архитектура репозиториев

* **`bod11mik/python-course`** — открытый репозиторий материалов курса. Содержит шаблоны заданий и конспекты.


* **`bod11mik/homework-<фамилия>`** — закрытый личный репозиторий студента. Вся сдача, обсуждение и проверка кода проходят исключительно в нём через Pull Request.



---

## 👨‍🎓 Раздел 1. Студенту: настройка и рабочий процесс

### Этап 1. Подготовка рабочего окружения (разово)

1. **Установка GitHub Desktop:**
* Скачайте установщик с официального сайта: [desktop.github.com](https://desktop.github.com/?utm_source=gemini).


* Выполните вход в свой аккаунт через верхнее меню: `File` → `Options` → `Accounts` → `Sign in`.




2. *(Опционально)* **Установка локального Python и Jupyter:**
* Если вы работаете на локальном компьютере: установите **Python** (с сайта [python.org](https://www.python.org/?utm_source=gemini), обязательно включив галочку **Add python.exe to PATH**).


* Откройте консоль и установите Jupyter:
```text
pip install notebook

```


* Если вы выполняете задания в облачных сервисах (Google Colab и аналоги), локальная установка не требуется.


3. **Принятие приглашения в репозиторий:**
* Попросить добавить вас в ваш репозиторий в организации для возможности сдавать домашки (К преподавателю либо к Solyanka12)


* Перейдите в почту или откройте раздел уведомлений на GitHub (`[github.com/notifications](https://github.com/notifications)`).


* Откройте приглашение в репозиторий `bod11mik/homework-<вашафамилия>` и нажмите кнопку **Accept invitation**.




4. **Клонирование репозитория на компьютер:**
* В GitHub Desktop выберите `File` → `Clone repository...`.


* Во вкладке **GitHub.com** найдите в поиске ваш репозиторий `homework-<вашафамилия>` и нажмите **Clone**.


* *Если репозиторий не отобразился*: перейдите во вкладку **URL**, вставьте `[https://github.com/bod11mik/homework-](https://github.com/bod11mik/homework-)<вашафамилия>.git` и нажмите **Clone**.


<img width="963" height="652" alt="изображение" src="https://github.com/user-attachments/assets/d416f711-b492-41f4-b465-9d60b372d2cc" />



5. **Настройка игнорирования служебных файлов (строго в ветке `main`):**
* Убедитесь, что в GitHub Desktop сверху в поле **Current branch** выбрана ветка **`main`**.
* Откройте меню: `Repository` → `Repository settings...`.


* Перейдите во вкладку **Ignored files**.


* Вставьте в текстовое поле следующий блок:
```gitignore
".ipynb_checkpoints/" 
/.ipynb_checkpoints

```


* Нажмите кнопку **Save**.


* Нажмите кнопку **Commit to main**, затем сверху нажмите **Pull origin**.




<img width="963" height="664" alt="изображение" src="https://github.com/user-attachments/assets/5c9a7d26-4697-489a-9dad-430268422707" />

<img width="599" height="413" alt="изображение" src="https://github.com/user-attachments/assets/3ca0db4a-7a61-47e1-b38c-e5c42486288e" />

<img width="964" height="655" alt="изображение" src="https://github.com/user-attachments/assets/fc5988a1-b964-49ec-ade4-861a72e6ad87" />


---

### Этап 2. Выполнение и отправка задания (для каждого ДЗ)

> ⚠️ **Критически важное правило:** сначала создаётся отдельная ветка под задание, и только после этого скачивается файл ноутбука. Если закоммитить решение напрямую в ветку `main`, Pull Request создать не удастся.
> 
> 

1. **Создание рабочей ветки:**
* В GitHub Desktop нажмите на меню **Current branch**.
* Нажмите **New branch**, введите имя ветки по номеру задачи (например, `hw-2.1`) и нажмите **Create branch**.


* Убедитесь, что в верхнем поле **Current branch** отображается `hw-2.1`.


<img width="970" height="660" alt="изображение" src="https://github.com/user-attachments/assets/3d711c81-ec7a-4990-a37d-35c4412bb7bf" />


2. **Получение шаблона и решение:**
* Откройте в браузере репозиторий курса: `[github.com/bod11mik/python-course](https://github.com/bod11mik/python-course)`.


* Перейдите к файлу нужной домашки (например, `hw_2_1.ipynb`).


* Нажмите кнопку **Download** (иконка стрелки вниз) и сохраните файл в локальную папку вашего репозитория `homework-<вашафамилия>`.



<img width="1509" height="435" alt="изображение" src="https://github.com/user-attachments/assets/487bbe12-a90f-48ad-810f-32c2262ce2c4" />


* Откройте файл в Jupyter Notebook и выполните задание.


* Сохраните файл (`Ctrl + S`).




3. **Фиксация и отправка изменений (Commit & Push):**
* Перейдите в GitHub Desktop — во вкладке **Changes** появится изменённый файл `hw_2_1.ipynb`.
* Убедитесь, что синяя кнопка коммита называется **Commit to hw-2.1** (не к `main`!).
* Нажмите **Commit to hw-2.1**.


* В верхней панели нажмите кнопку **Publish branch** (при первом коммите) или **Push origin**.




<img width="967" height="661" alt="изображение" src="https://github.com/user-attachments/assets/aaaa11bc-acd2-4e15-b82b-1aa66f2bb56d" />


4. **Оформление Pull Request:**
* Нажмите синюю кнопку **Create Pull Request** (или шорткат `Ctrl + R`).


* В браузере проверьте направление:
```text
base: main ← compare: hw-2.1

```



* Нажмите зелёную кнопку **Create pull request**.


* В правом сайдбаре в блоке **Reviewers** нажмите шестерёнку и выберите преподавателя.



<img width="961" height="656" alt="изображение" src="https://github.com/user-attachments/assets/5b26ad00-b2a4-4347-b1dc-a8d4b32ad4dc" />

<img width="1870" height="948" alt="изображение" src="https://github.com/user-attachments/assets/94e05889-1883-4b16-b168-3d61f72ce1a3" />



---

### Этап 3. Доработка замечаний (статус «Request changes»)

1. Создавать новые ветки или новые Pull Request **запрещено**.


2. В GitHub Desktop проверьте, что в поле **Current branch** выбрана ветка `hw-2.1`.
3. Откройте файл решения, исправьте указанные места кода и сохраните файл.


4. В GitHub Desktop закоммитьте изменения кнопкой **Commit to hw-2.1** и нажмите **Push origin**.


5. Изменения автоматически добавятся в ранее открытый Pull Request.



---

## 👨‍🏫 Раздел 2. Преподавателю: организация и проверка

### 1. Добавление заданий и доступ студентов

* Новые ноутбуки домашних заданий загружаются в открытый репозиторий `bod11mik/python-course` напрямую в ветку `main`.


* Для выдачи доступа студенту к его личному репозиторию `bod11mik/homework-<фамилия>`:
1. Перейдите во вкладку `Settings` → `Collaborators and teams` (или `Collaborators`).


2. Нажмите **Add people**, введите ник студента, назначьте роль **Write** и отправьте инвайт.





### 2. Алгоритм проверки работ

1. Перейдите во вкладку **Pull requests** репозитория студента и откройте нужный запрос.


2. Откройте вкладку **Files changed** для просмотра разницы в коде.


3. Чтобы оставить комментарий к строке кода: наведите курсор на строку, нажмите значок **`+`**, введите текст и нажмите **Add single comment**.


4. Нажмите кнопку **Review changes** / **Submit review** в верхнем правом углу:


* **Approve** — решение зачтено.


* **Request changes** — отправлено на доработку (студент исправляет код и пушит в ту же ветку).




5. В правом меню в разделе **Labels** выставьте соответствующую оценку (например, `10/10`).