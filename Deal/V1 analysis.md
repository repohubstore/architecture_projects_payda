# Сделка ↔ Документы: Связывание и управление

# ЧАСТЬ I — Анализ и проектирование

---

## 2. Контекст и цели

### 2.1 Проблема

Сейчас Сделка существует **только в Веб мобильном приложении**, а документы (СНО, Реализация, ЭСФ) — **только в веб-версии** pro.payda.kz. Между ними нет прямого взаимодействия: бухгалтер не может из Сделки создать или увидеть документы, и наоборот.

### 2.2 Цель

Сделать Сделку **центром управления документами** в pro.payda.kz Web, где бухгалтер видит полную картину: какие документы созданы, какие остаётся создать, и может выполнять все действия из одного экрана.


## 3. Текущее состояние

### 3.1 Доступность платформ

| Сущность | Web(мобилка) / Мобильное | Web-версия (pro.payda.kz) |
|----------|:------------------------:|:-------------------------:|
| Сделка |   ✅ Создание, просмотр   |       ❌ Отсутствует       |
| СНО |        Частичный         |       ✅ Полный CRUD       |
| Реализация (АВР/Накладная) |            —             |       ✅ Полный CRUD       |
| ЭСФ |            —             |       ✅ Полный CRUD       |

### 3.2 Текущие связи между документами

[![App Platorm](https://img.plantuml.biz/plantuml/svg/RLJ1Jjj04BtxAqRXK918816a5KeZGeIbNdf9fHwg7ZRn9aHnTgEr4OAs4WIL7a2gmhcKLkgrKe24XfAulp3-XNv9PzTEC1GVh9sTsNbltZvxtVEPyhVRBfGgwHSLote2p-c1y23iuWXlSMHYosirHOSfreOggxKQIcuBfonTgM3EBjaRTZbHKPFjZXHS-1L_r-MWUCrdek7oH8d3wspRzMqf_9UipQ6acinzF5zfxd78hYIItXPpv4vJDA3EN2_Prj2gIIMuWkoobSnCIS0x2s13AeUhcFz6lfmhsthtlydCOtr8Dc9AoHtJ92vQVPfVpfSeVhNLhBK4zpp8PdBwK8VwiGQ757x102-CdB-n3-y1Jt685u3ZU_lpLFSTUmifq_wESOfs1tJ0LAM0UIGFSs5kCs-lR9Rk8RtcLUWecUcmNOTbMdlKinSUXX_n2ljuIrSw3FSVxN-6NqrdJyW7kM-4tDT6m5_O3uzm57wEAXdTwFtIdzJeXqboh_uWTquj-c4txE6rgI26RRA84VbPULLF4LiFUmPhGbmFqdGg8FAZMA0_uJuH-4JnXEA_HwTaL2ePui0Ozf8ImuNOiK92EbsCUEgNYJInMH1pk4C-eqbrZwlff0H9DqIWH1qduJ4EzPTnG0jz6QD5q3GXINAAhZ4ocQ8Hb42ZjQOo7NosOPdRJB_PQZeE5s_9sc9AUqRid2Xeg-XHnpIvmH3Ivr2LlY_R8EknAKZEhBrCuXUgnOV72alL8cMITWAZT9-qxWAD6919JcW_02Dr094r0EZOF4aTKFc0oYT6Z1iWjSRwdhIpI1aZ1zuiHgT7E5wBF7vD-q6aLQB9fJ74oO8LiItKz0UrDbUsSxdSPl4num7zZYANHKZwhWOQ9po6-6yL4uu8n927UbBTXK8oI67981MD75mue8Mqh7LQqezmjlW7)](https://img.plantuml.biz/plantuml/svg/RLJ1Jjj04BtxAqRXK918816a5KeZGeIbNdf9fHwg7ZRn9aHnTgEr4OAs4WIL7a2gmhcKLkgrKe24XfAulp3-XNv9PzTEC1GVh9sTsNbltZvxtVEPyhVRBfGgwHSLote2p-c1y23iuWXlSMHYosirHOSfreOggxKQIcuBfonTgM3EBjaRTZbHKPFjZXHS-1L_r-MWUCrdek7oH8d3wspRzMqf_9UipQ6acinzF5zfxd78hYIItXPpv4vJDA3EN2_Prj2gIIMuWkoobSnCIS0x2s13AeUhcFz6lfmhsthtlydCOtr8Dc9AoHtJ92vQVPfVpfSeVhNLhBK4zpp8PdBwK8VwiGQ757x102-CdB-n3-y1Jt685u3ZU_lpLFSTUmifq_wESOfs1tJ0LAM0UIGFSs5kCs-lR9Rk8RtcLUWecUcmNOTbMdlKinSUXX_n2ljuIrSw3FSVxN-6NqrdJyW7kM-4tDT6m5_O3uzm57wEAXdTwFtIdzJeXqboh_uWTquj-c4txE6rgI26RRA84VbPULLF4LiFUmPhGbmFqdGg8FAZMA0_uJuH-4JnXEA_HwTaL2ePui0Ozf8ImuNOiK92EbsCUEgNYJInMH1pk4C-eqbrZwlff0H9DqIWH1qduJ4EzPTnG0jz6QD5q3GXINAAhZ4ocQ8Hb42ZjQOo7NosOPdRJB_PQZeE5s_9sc9AUqRid2Xeg-XHnpIvmH3Ivr2LlY_R8EknAKZEhBrCuXUgnOV72alL8cMITWAZT9-qxWAD6919JcW_02Dr094r0EZOF4aTKFc0oYT6Z1iWjSRwdhIpI1aZ1zuiHgT7E5wBF7vD-q6aLQB9fJ74oO8LiItKz0UrDbUsSxdSPl4num7zZYANHKZwhWOQ9po6-6yL4uu8n927UbBTXK8oI67981MD75mue8Mqh7LQqezmjlW7)

### 3.3 Ограничения

1. **Сделка → СНО** работает только при создании Сделки (веб мобилка вызывает Сервис Сделки с блоком СНО либо без).
2. Нет механизма создания Реализации или ЭСФ **от Сделки**.
3. Нет web-экрана Сделки — бухгалтер не видит Сделки в pro.payda.kz.
4. Документы связаны между собой через `связанных документов`, но **Сделка не является участником** этой системы.

---

## 4. Целевое состояние

[![App Platorm](https://img.plantuml.biz/plantuml/svg/fPJFIW9H5CRtynGNMag9uvWbEcYeorhKBboCQI2D6ZeHf89Pk36GL79JMj0sC54JAv_Xt5VmIJhtpZWrfeOqYncut--SU_vyZ3-hAHajgwWQETXRtma9sPD4wbJ9A4aIYnyhPweMJgUqNIKP9u5CGb7dw_k9YpXnI49E82HdmnSXtgWCJz23Fhp323faSdqdYLvxLEQgpsT23HZ3Y5x11wAVj4Ghir1kZNyuxI1sWcaVeCKeOddo310Py8YfEdZl4DwWGyimfDLld6DEXhrWfkS5UIG6j3571qkwXO5P566TEBV9eYVFT9ThcLviB5GDVThmKLfDPpnhOZ0WII5vqgmIgCEObd1aNHXxxLoNMSKhaq67A8bXdQmHMiI1lVA0_XnuC-HsRpbqk0K376mF-JwEvfADLkUDeZUMDlSlrRZX45fOvuWMQGKhk8dWGHFBuGR2NVCZCsWrsCRSDKRRzFZYETx6uGoXIwlSJMO0qZFZiOPEnnBXLHSijhV6XTNqkSUmzQzDtjVDVKpAjRdU_YjcPkLJtyyXferOZAzpFxPS40g2FvwAiR_65m00)](https://img.plantuml.biz/plantuml/svg/fPJFIW9H5CRtynGNMag9uvWbEcYeorhKBboCQI2D6ZeHf89Pk36GL79JMj0sC54JAv_Xt5VmIJhtpZWrfeOqYncut--SU_vyZ3-hAHajgwWQETXRtma9sPD4wbJ9A4aIYnyhPweMJgUqNIKP9u5CGb7dw_k9YpXnI49E82HdmnSXtgWCJz23Fhp323faSdqdYLvxLEQgpsT23HZ3Y5x11wAVj4Ghir1kZNyuxI1sWcaVeCKeOddo310Py8YfEdZl4DwWGyimfDLld6DEXhrWfkS5UIG6j3571qkwXO5P566TEBV9eYVFT9ThcLviB5GDVThmKLfDPpnhOZ0WII5vqgmIgCEObd1aNHXxxLoNMSKhaq67A8bXdQmHMiI1lVA0_XnuC-HsRpbqk0K376mF-JwEvfADLkUDeZUMDlSlrRZX45fOvuWMQGKhk8dWGHFBuGR2NVCZCsWrsCRSDKRRzFZYETx6uGoXIwlSJMO0qZFZiOPEnnBXLHSijhV6XTNqkSUmzQzDtjVDVKpAjRdU_YjcPkLJtyyXferOZAzpFxPS40g2FvwAiR_65m00)

[//]: # (@startsalt TO-BE)

[//]: # (skinparam defaultFontName Arial)

[//]: # (skinparam defaultFontSize 14)

[//]: # ({)

[//]: # (  {+)

[//]: # (    <b>Сделка №42</b>)

[//]: # (    ==)

[//]: # (    <b>Документы</b>)

[//]: # (    ==)

[//]: # (    {#)

[//]: # (      <b>1 / СНО</b>              | <b>2 / Реализация</b>      | <b>3 / ЭСФ</b>              | <b>4 / Платёж</b>)

[//]: # (      №39                         | №55                         | —                           | —)

[//]: # (      <color:#2DA44E>● Готово</color> | <color:#2DA44E>● Готово</color> | <color:#D1242F>● В работе</color> | <color:#6E7781>● Ожидается</color>)

[//]: # (      .                           | .                           | .                           | .)

[//]: # (      [Открыть] [Заменить]        | [Открыть] [Заменить]        | [+ Создать] [Привязать]     | [<color:#6E7781>Создать</color>])

[//]: # (    })

[//]: # (    ==)

[//]: # (    <color:#6E7781>Flow: СНО <color:#2DA44E>✓</color> → Реализация <color:#2DA44E>✓</color> → <color:#D1242F>ЭСФ</color> → <color:#6E7781>Платёж</color></color>)

[//]: # (  })

[//]: # (})

[//]: # (@endsalt)


**Ключевые принципы:**

1. **Сделка — единое окно.** Бухгалтер видит все документы Сделки на одном экране.
2. **Создание через автозаполнение.** При создании документа от Сделки — форма открывается с подставленными данными пример: контрагент, товары, суммы.
3. **Связывание из Сделки.** Все привязки и отвязки документов — через экран Сделки.
4. **Подтверждение вместо неожиданных связи.** При создании дочернего документа (Реализация от СНО) — система предлагает привязать к Сделке, а не делает это молча.

---

## 5. Функциональные требования

### FR-1. Web-экран Сделки

| ID | Требование | Приоритет |
|----|------------|-----------|
| FR-1.1 | Список Сделок организации с пагинацией и фильтрами |  |
| FR-1.2 | Карточка Сделки с информацией: контрагент, товары/услуги, условия, сумма |  |
| FR-1.3 | Блок «Документы» с визуализацией Flow-шагов (слоты) |  |

### FR-2. Создание документов от Сделки

| ID | Требование | Приоритет |
|----|------------|-----------|
| FR-2.1 | Кнопка «Создать СНО» на экране Сделки → открывает существующую форму СНО с автозаполнением |  |
| FR-2.2 | Кнопка «Создать Реализацию» → открывает форму АВР/Накладной с автозаполнением |  |
| FR-2.3 | Кнопка «Создать ЭСФ» → доступна только при наличии Реализации |  |
| FR-2.4 | После сохранения документа — автоматическая привязка к Сделке |  |

### FR-3. Связывание существующих документов

| ID | Требование | Приоритет |
|----|------------|-----------|
| FR-3.1 | Кнопка «Привязать» на пустом слоте → модальное окно выбора документа из списка |  |
| FR-3.2 | Кнопка «Заменить» на заполненном слоте → отвязать текущий + привязать новый |  |
| FR-3.3 | Кнопка «Отвязать» → удалить связь (документ не удаляется) |  |
| FR-3.4 | Запрет привязки документа, уже привязанного к другой Сделке |  |

### FR-4. Транзитивная привязка (подтверждение)

| ID | Требование | Приоритет |
|----|------------|-----------|
| FR-4.1 | При создании Реализации от СНО, входящего в Сделку — показать уведомление: «СНО входит в Сделку №X. Привязать Реализацию?» |  |
| FR-4.2 | При создании ЭСФ от Реализации, входящей в Сделку — аналогичное уведомление |  |
| FR-4.3 | Если слот уже занят — уведомление: «В Сделке уже есть Реализация №Y. Заменить?» |  |
| FR-4.4 | Пользователь может отказаться от привязки |  |


---

## 6. Пользовательские сценарии

### UC-1. Создание СНО от Сделки

**Предусловие:** МСБ создал Сделку без СНО.

| Шаг | Действие                                             | Результат                                                                              |
|-----|------------------------------------------------------|----------------------------------------------------------------------------------------|
| 1 | Бухгалтер открывает список Сделок в pro.payda.kz | Отображается список сделок организации                                                 |
| 2 | Открывает карточку Сделки №42                        | Видит данные сделки и блок «Документы» со слотом СНО = «Не создан»                     |
| 3 | Нажимает «Создать СНО»                               | Открывается форма создания СНО с автозаполнением (контрагент, товары, суммы из Сделки) |
| 4 | Проверяет/редактирует данные, нажимает «Сохранить»   | СНО создан и автоматически привязан к Сделке                                           |
| 5 | Возвращается в Сделку                                | Слот СНО = «Готов СНО №39»                                                             |

### UC-2. Привязка существующего СНО к Сделке

**Предусловие:** Сделка без СНО. СНО №39 уже создан отдельно.

| Шаг | Действие | Результат |
|-----|----------|-----------|
| 1 | Бухгалтер открывает карточку Сделки №42 | Слот СНО = «Не создан» |
| 2 | Нажимает «Привязать» на слоте СНО | Открывается модальное окно со списком СНО организации |
| 3 | Выбирает СНО №39 | Документ привязан |
| 4 | Слот обновляется | Слот СНО = «Готов СНО №39» |

> **Альтернативный поток:** если СНО №39 уже привязан к другой Сделке — система показывает ошибку: «СНО №39 уже привязан к Сделке №50. Сначала отвяжите.»

### UC-3. Создание Реализации от Сделки

**Предусловие:** Сделка имеет или не имеет СНО.

| Шаг | Действие | Результат                                                                               |
|-----|----------|-----------------------------------------------------------------------------------------|
| 1 | Бухгалтер открывает карточку Сделки №42 | Видит слоты: СНО (Готов или пусто), Реализация (пусто)    прим: возможно без СНО запрет |
| 2 | Нажимает «Создать Реализацию» | Открывается форма АВР/Накладной с автозаполнением из Сделки / СНО                       |
| 3 | Сохраняет | Реализация создана и привязана к Сделке                                                 |

### UC-4. Транзитивная привязка — Реализация от СНО

**Предусловие:** Сделка №42 имеет СНО №39. Бухгалтер работает на экране СНО.

| Шаг | Действие | Результат |
|-----|----------|-----------|
| 1 | Бухгалтер открывает СНО №39 | Экран СНО (не Сделки) |
| 2 | Нажимает «Создать Реализацию на основании СНО» | Форма Реализации с автозаполнением из СНО |
| 3 | Сохраняет Реализацию | Реализация создана, связана с СНО через `cвязанный документ` |
| 4 | Система показывает уведомление | «СНО №39 входит в Сделку №42. Привязать Реализацию к Сделке?» [Да] [Нет] |
| 5а | Нажимает «Да» | Реализация привязана к Сделке. В Сделке появляется в слоте «Реализация» |
| 5б | Нажимает «Нет» | Реализация не привязана к Сделке. Можно привязать позже вручную |

### UC-5. Транзитивная привязка — ЭСФ от Реализации

**Предусловие:** Сделка №42 имеет Реализацию №55. Бухгалтер работает на экране Реализации.

| Шаг | Действие | Результат |
|-----|----------|-----------|
| 1 | Открывает Реализацию №55 | Экран Реализации |
| 2 | Нажимает «Создать ЭСФ на основании Реализации» | Форма ЭСФ с автозаполнением |
| 3 | Сохраняет ЭСФ | ЭСФ создана, связана с Реализацией через `cвязанный документ` |
| 4 | Уведомление | «Реализация №55 входит в Сделку №42. Привязать ЭСФ к Сделке?» [Да] [Нет] |
| 5 | Нажимает «Да» | ЭСФ привязан к Сделке |

### UC-6. Замена документа (перевязка)

**Предусловие:** Сделка №42 имеет СНО №5. Нужно заменить на СНО №9.

| Шаг | Действие | Результат                        |
|-----|----------|----------------------------------|
| 1 | Открывает Сделку №42 | Слот СНО = «Готов СНО №5»        |
| 2 | Нажимает «Заменить» | Модальное окно выбора нового СНО |
| 3 | Выбирает СНО №9 | СНО №5 отвязан, СНО №9 привязан  |
| 4 | Слот обновляется | Слот СНО = «Готов СНО №9»            |

> СНО №5 не удаляется — просто теряет связь со Сделкой.

---


## 8. Фазы реализации (дорожная карта)

### Общий Flow — цикл работы Сделки

[![App Platorm](https://img.plantuml.biz/plantuml/svg/pLRDIXjH6DtFKtpW9g6jehXAqcYf-W8jT56wc9Y93ewPa4mgYekOr9QIecXBwSAV5joLmZHDD4rC19_Wkw_Wa_JSEpFD64S9bD8I23FtVZ_ddE_ScyoM7Bteb5SjMYXRre9bhscb5JDVq8lwAcNqnPMbebtEPn_RbbsaiOLv-Gb5P8sSNhQS1JllF34t39gS2ctgYuxvqdJMvqnzrSvd1q6JsYOVy1VUepKZGtpEVVxERUvoXrsQeDZrbVYcfa1g2QJq-OoRx8ezKIMyDhabWqGjgULjnw2YkRJi90XfVUw9ggYmopyGW-Vx9AfORI2v8kfusn8rD3fdzxwiTCX7CRv0GflF4nwcK-vnd_3L8eG22P-9kYfG5U_YuB0dQc8RzLtkedPBL2XMADhZ1Nqzgu-lRD0p8mFm2Jx2RaTsbSc8kmwTk04mVC5jV7UubKJ6Fc0qiL2LErtkesCzuSEav_G2a3yZ7uqHU0P4hn6yw-zyGzo9V4vgPWvgUbdGe0PAq68cJiwoaSVE1wYh4VbHWRPW9rb3Ao3-IMeERVB5QOXTrH11WphNScL5eWIQkkZNbWehpfTVXtieO9VTf9zm0fuL6HuG5LjKA1evqxBGmqNhgifteLKVc7gI31gqua45r1VRQkWzm9HD7wG7nOBctADxGtImn9tGLEGKY0ohPA3pyJ3nEnZUY1tGsuUQCBM2fpo0oOK7xofBYhVOt0BJ1fvtyDOMspw50Kirpr48vBDcJlDf7CgkSSrRarMKhm9v7b9gKHxonDZKtAFfwVbqAfE-EdYVciYaKnDg9-tRAS9ulutm2PH28DfIgL6SSBFcZYTSs1KXEs2iSfuHmnvIXTramD_71h8UgiXJAQL0cP4GKaY_06tKgGmxJ-91t5DRB-6UYZBCy1pfwjN7wQaPhu4Qm37ADQL3v9NZNHFXm-WVwjlGt5Je3klxdWditehAZeKlomj5zLH6Dg1jJRoHzuxOYOViE6p0A9IZsr7TTdziG5NbxrZk1hq0LOG1ermMQKVlZhz5Fsu7JBomVsT07-P_PpaFrqWcIuJjHCC_FwAUnByJkw3DeWV-Hlq2)](https://img.plantuml.biz/plantuml/svg/pLRDIXjH6DtFKtpW9g6jehXAqcYf-W8jT56wc9Y93ewPa4mgYekOr9QIecXBwSAV5joLmZHDD4rC19_Wkw_Wa_JSEpFD64S9bD8I23FtVZ_ddE_ScyoM7Bteb5SjMYXRre9bhscb5JDVq8lwAcNqnPMbebtEPn_RbbsaiOLv-Gb5P8sSNhQS1JllF34t39gS2ctgYuxvqdJMvqnzrSvd1q6JsYOVy1VUepKZGtpEVVxERUvoXrsQeDZrbVYcfa1g2QJq-OoRx8ezKIMyDhabWqGjgULjnw2YkRJi90XfVUw9ggYmopyGW-Vx9AfORI2v8kfusn8rD3fdzxwiTCX7CRv0GflF4nwcK-vnd_3L8eG22P-9kYfG5U_YuB0dQc8RzLtkedPBL2XMADhZ1Nqzgu-lRD0p8mFm2Jx2RaTsbSc8kmwTk04mVC5jV7UubKJ6Fc0qiL2LErtkesCzuSEav_G2a3yZ7uqHU0P4hn6yw-zyGzo9V4vgPWvgUbdGe0PAq68cJiwoaSVE1wYh4VbHWRPW9rb3Ao3-IMeERVB5QOXTrH11WphNScL5eWIQkkZNbWehpfTVXtieO9VTf9zm0fuL6HuG5LjKA1evqxBGmqNhgifteLKVc7gI31gqua45r1VRQkWzm9HD7wG7nOBctADxGtImn9tGLEGKY0ohPA3pyJ3nEnZUY1tGsuUQCBM2fpo0oOK7xofBYhVOt0BJ1fvtyDOMspw50Kirpr48vBDcJlDf7CgkSSrRarMKhm9v7b9gKHxonDZKtAFfwVbqAfE-EdYVciYaKnDg9-tRAS9ulutm2PH28DfIgL6SSBFcZYTSs1KXEs2iSfuHmnvIXTramD_71h8UgiXJAQL0cP4GKaY_06tKgGmxJ-91t5DRB-6UYZBCy1pfwjN7wQaPhu4Qm37ADQL3v9NZNHFXm-WVwjlGt5Je3klxdWditehAZeKlomj5zLH6Dg1jJRoHzuxOYOViE6p0A9IZsr7TTdziG5NbxrZk1hq0LOG1ermMQKVlZhz5Fsu7JBomVsT07-P_PpaFrqWcIuJjHCC_FwAUnByJkw3DeWV-Hlq2)

[//]: # (```plantuml)

[//]: # (@startuml FullFlow)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 12)

[//]: # (skinparam activityDiamondFontSize 11)

[//]: # (|МСБ web мобилка / &#40;мобилка&#41;|)

[//]: # (start)

[//]: # (:Создаёт Сделку;)

[//]: # (note right: контрагент, товары, сумма, СНО&#40;прим: можно не указывать&#41;)

[//]: # (|Бухгалтер &#40;pro.payda.kz Web&#41;|)

[//]: # (:Открывает Сделку в списке;)

[//]: # (:Видит слоты: СНО [ ], Реализация [ ], ЭСФ [ ];)

[//]: # (if &#40;СНО нужен?&#41; then &#40;Да&#41;)

[//]: # (  if &#40;Создать новый или привязать?&#41; then &#40;Создать&#41;)

[//]: # (    :Нажимает «Создать СНО»;)

[//]: # (    :Форма СНО с prefill &#40;автозаполнение&#41;;)

[//]: # (    :Сохраняет -> СНО создан + привязан к Сделке;)

[//]: # (  else &#40;Привязать&#41;)

[//]: # (    :Нажимает «Привязать»;)

[//]: # (    :Выбирает из списка существующих СНО;)

[//]: # (    :СНО привязан к Сделке;)

[//]: # (  endif)

[//]: # (else &#40;Нет&#41;)

[//]: # (endif)

[//]: # (:Слот СНО = <color:#2DA44E><b>✓</b></color>;)

[//]: # (if &#40;Реализация&#41; then &#40;Из Сделки&#41;)

[//]: # (  :Нажимает «Создать Реализацию»;)

[//]: # (  :Форма с prefill -> сохраняет -> привязана;)

[//]: # (else &#40;Из СНО&#41;)

[//]: # (  :Открывает СНО -> «Создать Реализацию от СНО»;)

[//]: # (  :Реализация создана;)

[//]: # (  :Toast: «Привязать к Сделке №42?»;)

[//]: # (  if &#40;Подтвердить?&#41; then &#40;Да&#41;)

[//]: # (    :Реализация привязана к Сделке;)

[//]: # (  else &#40;Нет&#41;)

[//]: # (    :Не привязана &#40;можно позже вручную&#41;;)

[//]: # (  endif)

[//]: # (endif)

[//]: # (:Слот Реализация = <color:#2DA44E><b>✓</b></color>;)

[//]: # (if &#40;ЭСФ&#41; then &#40;Из Сделки&#41;)

[//]: # (  :Нажимает «Создать ЭСФ»;)

[//]: # (  :Форма с prefill -> сохраняет -> привязана;)

[//]: # (else &#40;Из Реализации&#41;)

[//]: # (  :Открывает Реализацию -> «Создать ЭСФ от Реализации»;)

[//]: # (  :ЭСФ создана;)

[//]: # (  :Toast: «Привязать к Сделке №42?»;)

[//]: # (  if &#40;Подтвердить?&#41; then &#40;Да&#41;)

[//]: # (    :ЭСФ привязана к Сделке;)

[//]: # (  else &#40;Нет&#41;)

[//]: # (    :Не привязана &#40;можно позже вручную&#41;;)

[//]: # (  endif)

[//]: # (endif)

[//]: # (:Слот ЭСФ = <color:#2DA44E><b>✓</b></color>;)

[//]: # (:Сделки заполнены;)

[//]: # (stop)

[//]: # (@enduml)

[//]: # (```)

---

# ПРИЛОЖЕНИЯ — Альтернативные сценарии

---

## A. Каскадное обновление Списки(Items) — три сценария

**Ситуация:** Сделка → СНО → Реализация. Бухгалтер изменил Список(Items) в СНО. Что должно произойти с Реализацией и Сделкой?

### Сценарий А: «Ничего не делаем» (snapshot)

[![App Platorm](https://img.plantuml.biz/plantuml/svg/hLDDIyD04BtdLmpreWkbQQgYWk872NZkKNjOksijfXj9KWH5y0Fqe5Wy2O9V_w2AqcYD7lm3i__8MLkjeWSf4aBOpBmtC-_DJaSn3-DwpOUYuclHIX0NorBni1hCMD5gLQtnaDTWYPTNAs5GLs8ky8CG1ZpNF5yoX5pcTJ_s0XKNgniIyevbXR8SSrNn9MGOmqkzZGde7Np65jvX4rDCC64C1hkdL1_YFU0Z9RnWehVrdZxMktf7DuOoCE2EUIFkE6nQ06KU2iZWDU7kiKs0vgAQZsKjWabOm3F2fuJQmxO-qhlOrFl4re3NKt0e8JyCmxPToW2FG7mbEyUBFcaY5VI8hgYd9dMLq9HTJB-qt9SM4Gl8Yc1TPQTC8PZeATIWeFdr6IR0z_ZM3nFmcHne6vrDWq_KRFh-cXuw8Z16QdkULt3jVrDxKULoU4Fure-w-93BTSnmFapkpnN62hHCa_HryZ1gsunrodxMqoUO0jw-BzO17MczkgL9HCVCxCxD5lxPoRzCRdph3MySTo2xi58LGgfIptgdO_SlCOCdhwUb4dIJtm00)](https://img.plantuml.biz/plantuml/svg/hLDDIyD04BtdLmpreWkbQQgYWk872NZkKNjOksijfXj9KWH5y0Fqe5Wy2O9V_w2AqcYD7lm3i__8MLkjeWSf4aBOpBmtC-_DJaSn3-DwpOUYuclHIX0NorBni1hCMD5gLQtnaDTWYPTNAs5GLs8ky8CG1ZpNF5yoX5pcTJ_s0XKNgniIyevbXR8SSrNn9MGOmqkzZGde7Np65jvX4rDCC64C1hkdL1_YFU0Z9RnWehVrdZxMktf7DuOoCE2EUIFkE6nQ06KU2iZWDU7kiKs0vgAQZsKjWabOm3F2fuJQmxO-qhlOrFl4re3NKt0e8JyCmxPToW2FG7mbEyUBFcaY5VI8hgYd9dMLq9HTJB-qt9SM4Gl8Yc1TPQTC8PZeATIWeFdr6IR0z_ZM3nFmcHne6vrDWq_KRFh-cXuw8Z16QdkULt3jVrDxKULoU4Fure-w-93BTSnmFapkpnN62hHCa_HryZ1gsunrodxMqoUO0jw-BzO17MczkgL9HCVCxCxD5lxPoRzCRdph3MySTo2xi58LGgfIptgdO_SlCOCdhwUb4dIJtm00)

[//]: # ()
[//]: # (```plantuml)

[//]: # (@startuml SnapshotScenarioA)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 12)

[//]: # ()
[//]: # (rectangle "**При создании** &#40;данные копируются&#41;" #E8F5E9 {)

[//]: # (  card "Сделка\nItems = [Консультация × 2 = 14 400]" as d)

[//]: # (  card "СНО\nItems = [Консультация × 2 = 14 400]" as sno)

[//]: # (  card "Реализация\nItems = [Консультация × 2 = 14 400]" as sale)

[//]: # ()
[//]: # (  d -down-> sno : копия)

[//]: # (  sno -down-> sale : копия)

[//]: # (})

[//]: # ()
[//]: # (rectangle "**После изменения СНО**" #FFF3E0 {)

[//]: # (  card "Сделка\nItems = [Консультация × 2 = 14 400]\n//без изменений//" as d2 #E8F5E9)

[//]: # (  card "СНО\nItems = [Консультация × **3** = **21 600**]\n//изменён вручную//" as sno2 #FFECB3)

[//]: # (  card "Реализация\nItems = [Консультация × 2 = 14 400]\n//без изменений//" as sale2 #E8F5E9)

[//]: # ()
[//]: # (  d2 -[hidden]down-> sno2)

[//]: # (  sno2 -[hidden]down-> sale2)

[//]: # (})

[//]: # (@enduml)

[//]: # (```)

| Плюсы | Минусы |
|-------|--------|
| Минимум рисков | Данные расходятся, бухгалтер не видит этого |
| Документы независимы, не ломают друг друга | Нужно вручную обновлять каждый документ |
| Простая реализация | |

### Сценарий Б: «Каскадное обновление вниз»

[![App Platorm](https://img.plantuml.biz/plantuml/png/RPBFIiD04CRl-nG3NYo88DxgeOLgmRDFi3QfXgP9IL84Jqr3zL1f4RosshEN68s6_edG9vXv8sStLVn726Htl_bztyocwWVI2xfj6shIRqZ3F7Gl7E6tBASZFTc6KzbedNbkrp5ghkrwi5K_KiytXM4sPTSEwguJd5YN9kpj2w6Xeeot5D40S8afhcYCAVNXE33RFc02ECC9JWy4osQOKKXzLYqn1ipn2LSOKuyYVCKC4unLgQ0G4wQyyNB5l8X6W0zS5EE2LRnDLmmQQUGzK-PyedRxTACovFYYfNEAocBz-2i8Q8HEgjCETmLETP2S0sG5v1ytWU-OGo6Z8Iv1kwXylAYi5vp6Qi8sJhc_HBLHAK5mRZgyTOVnpcUtNoOb0L3UPFjZXncVic5AFNv3kjOrGpKX6l5NI6Ceyco6Qzg-oKuJPQoyz9ZZ7rvyc34enUUYZvG9ZC_rdGpqr5ZCACUmckfgtOweyeB_cGy0
)](https://img.plantuml.biz/plantuml/png/RPBFIiD04CRl-nG3NYo88DxgeOLgmRDFi3QfXgP9IL84Jqr3zL1f4RosshEN68s6_edG9vXv8sStLVn726Htl_bztyocwWVI2xfj6shIRqZ3F7Gl7E6tBASZFTc6KzbedNbkrp5ghkrwi5K_KiytXM4sPTSEwguJd5YN9kpj2w6Xeeot5D40S8afhcYCAVNXE33RFc02ECC9JWy4osQOKKXzLYqn1ipn2LSOKuyYVCKC4unLgQ0G4wQyyNB5l8X6W0zS5EE2LRnDLmmQQUGzK-PyedRxTACovFYYfNEAocBz-2i8Q8HEgjCETmLETP2S0sG5v1ytWU-OGo6Z8Iv1kwXylAYi5vp6Qi8sJhc_HBLHAK5mRZgyTOVnpcUtNoOb0L3UPFjZXncVic5AFNv3kjOrGpKX6l5NI6Ceyco6Qzg-oKuJPQoyz9ZZ7rvyc34enUUYZvG9ZC_rdGpqr5ZCACUmckfgtOweyeB_cGy0
)

[//]: # ()
[//]: # (```plantuml)

[//]: # (@startuml CascadeDown)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 13)

[//]: # ()
[//]: # (start)

[//]: # (:Бух меняет Items в СНО;)

[//]: # ()
[//]: # (:Система обнаруживает)

[//]: # (связанную Реализацию;)

[//]: # ()
[//]: # (:Показать модалку:)

[//]: # («Items в СНО изменены.)

[//]: # (Обновить Реализацию)

[//]: # (по новым данным?»;)

[//]: # ()
[//]: # (if &#40;Ответ?&#41; then &#40;Да, обновить&#41;)

[//]: # (  :Items Реализации)

[//]: # (  пересчитываются по СНО;)

[//]: # (else &#40;Нет, оставить&#41;)

[//]: # (  :Ничего не происходит;)

[//]: # (endif)

[//]: # ()
[//]: # (stop)

[//]: # (@enduml)

[//]: # (```)

| Плюсы | Минусы |
|-------|--------|
| Удобно — бух обновляет один документ | Опасно для проведённых документов |
| Меньше ручной работы | Нужна проверка `status` перед обновлением |
| | Сложность реализации: какие именно поля обновлять? |

### Сценарий В: «Каскадное обновление вверх»

[![App Platorm](https://img.plantuml.biz/plantuml/svg/RLBDQi904BxlKmpqKg4KIc_se20LUYvzWAs9RJ0caiHBJ_uWFIXAeLSjddj9hQd1lu9FCFD6dTbeaL9osPdz_cOsnJ3IGTIikr3IOKLRzbr3XJN7Q-X0r-5ULseFWT_qh9Bl-W6SbA_bEq9OTbKttQZiUz6jysJ3nQLIHbBbyOMwr0DSOu8R6c527RY9x7e8E0ESuXWdLufXKqofJHr6hJ46tE87RZ2c5dNn2rESOInKHIs-cZDMa2iQK1kNR30KgRcqf3I2RmnSCcl1AXqQI09XnXaahtRlVs80soood2Ph_rpXnCJOidsQYHovAFp6BMJNrCSr6FMDCAKmceNTYiCuLJZ52KUUoGo574IFjiUjLupF3gF-xv5J0FbzpjysfjnbyuINaV3IdWsnBpkY8P_QD88istwzjXlQR3SMTwF8nvHf2Nvc4oICDvkLD-WTDin4ptAgyfH-GnMvu3_a1m00
)]()

[//]: # ()
[//]: # (```plantuml)

[//]: # (@startuml CascadeUp)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 13)

[//]: # ()
[//]: # (start)

[//]: # (:Бух меняет Items в СНО;)

[//]: # ()
[//]: # (:Система обнаруживает)

[//]: # (родительскую Сделку;)

[//]: # ()
[//]: # (:Показать модалку:)

[//]: # («Items в СНО изменены.)

[//]: # (Обновить Сделку)

[//]: # (по новым данным СНО?»;)

[//]: # ()
[//]: # (if &#40;Ответ?&#41; then &#40;Да, обновить Сделку&#41;)

[//]: # (  :Items Сделки)

[//]: # (  пересчитываются по СНО;)

[//]: # (else &#40;Нет&#41;)

[//]: # (  :Ничего не происходит;)

[//]: # (endif)

[//]: # ()
[//]: # (stop)

[//]: # (@enduml)

[//]: # (```)

| Плюсы | Минусы |
|-------|--------|
| Полная синхронизация | Требует версионности Сделки |
| Сделка всегда актуальна | Кто «главный»? Сделка или документ? |
| | Что если два документа обновляют Сделку по-разному? |


---

## B. Удаление связанного документа — три сценария

**Ситуация:** Сделка имеет СНО №39 → Реализация №55. Бухгалтер удаляет СНО №39.

### Стратегия А: «Мягкое отсоединение»
[![App Platorm](https://img.plantuml.biz/plantuml/svg/LP7BJi9058RtynGdSQFT6SB24XCIaHVW2IfCbL0wf0mRLrpKZIPDZN6dqRMRHY42bPhm1Fzv1P_4KqYyP3PpvdppppSprRxr8Zle1bJJWRQwONnRqzPhdgb-fntslCZhqedNx9n6PX2sZanW8jgf7nVZ3z7IlZS8RDs4jj4-rxHVKcgJh5maFE5Bl255ncFCU4WymNHJnbAE2Szum2DzNToN3YfATjnYZdU12kG6A-GkyGWPyb_uKArVS8SSI-4-CCDAUZ-v2LRhJA9y4tKKaOid8QHHv2BbAymvBiuhbrrfEuuaZyGjvOJ7CeiTX_39Gy5VnL6sY8HeO24qbeN3L08pB36JbLsHIqLY6v9pN5npgyxNM930_pptAag7BTh8oIkPdgfABN_m3G00
)]()

[//]: # (```plantuml)

[//]: # (@startuml DeleteSoftDetach)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 13)

[//]: # ()
[//]: # (start)

[//]: # (:Бухгалтер удаляет СНО №39;)

[//]: # ()
[//]: # (:Визуально: слот СНО =)

[//]: # («Документ удалён»;)

[//]: # ()
[//]: # (fork)

[//]: # (  :Реализация №55:)

[//]: # (  **остаётся** привязанной)

[//]: # (  к Сделке)

[//]: # (  &#40;самостоятельный документ&#41;;)

[//]: # (end fork)

[//]: # ()
[//]: # (stop)

[//]: # (@enduml)

[//]: # (```)

| Плюсы | Минусы                                        |
|-------|-----------------------------------------------|
| Реализация не ломается | «Битая» ссылка в Сделке плюс шаг разрушено    |
| Минимальное воздействие | Нужна визуальная обработка «удалённого» слота |
| Безопасно |                                               |

### Стратегия Б: «Каскадное отсоединение»

[![App Platorm](https://img.plantuml.biz/plantuml/svg/hLBTIW916BsVf_YWcrgw2H5fzqRGV86UO7974zTTsLrlklAdZAuqeO8WgUWs4bCIHNk5Rrx19-diec2Wq4NCpSmtvvplV6Sc7OJI3siLXxBAKQ7Ao20lRPLLeSoVYw1SSglIbnKwa_boqVTghftn7C-dlTn9j3OGjYh8cXFcF3SyBLqeEae84OiBaszrIr_n9mzuffiyrdNIBHx5nmwEJU8NVk8-BI_l4yUM0EEH1xh1Kq16FCU-GxpGrppH3GYWJBYTeTJa1GyZ-eZ7A4nv0dh1yyk2o5nZLl8eBTizCeoLr0qeSyEmOZp9eYovlrdF0C0ZJ_WB5jgWT7Peq7vaQktO16eRcRZFhzpZ3txWBXnr3tRtVeVdjpzrWuXoROg7HdBR-YBNPDA43k9hHIfnZ4Cy0i8tZ4E1Z1S4HtV4txeExX0F0twKFV5qC-2nXIQnkqWsbVe_MNmNhohI60R_yGS0)]()

[//]: # (```plantuml)

[//]: # (@startuml DeleteCascadeDetach)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 13)

[//]: # ()
[//]: # (start)

[//]: # (:Бухгалтер удаляет СНО №39;)

[//]: # ()
[//]: # (:Каскадная очистка слотов Сделки;)

[//]: # ()
[//]: # (fork)

[//]: # (  :слот СНО)

[//]: # (  → **очищен**;)

[//]: # (fork again)

[//]: # (  :слот Реализация)

[//]: # (  → **очищен** &#40;каскад:)

[//]: # (  Реализация ОТВЯЗАНА&#41;;)

[//]: # (fork again)

[//]: # (  :слот ЭСФ)

[//]: # (  → **очищен** &#40;каскад&#41;;)

[//]: # (end fork)

[//]: # ()
[//]: # (:Реализация №55: **существует**,)

[//]: # (но НЕ привязана к Сделке;)

[//]: # (:ЭСФ №77: **существует**,)

[//]: # (но НЕ привязана к Сделке;)

[//]: # ()
[//]: # (stop)

[//]: # (@enduml)

[//]: # (```)

| Плюсы                                               | Минусы                              |
|-----------------------------------------------------|-------------------------------------|
| Чистое состояние — нет orphan-ов(значить нету висящих состояние) | Бух может не ожидать каскадной отвязки |
| Консистентность данных                              | Потеря информации о привязках       |
|                                                     | Бух: моя Реализация из Сделки?!     |

### Стратегия В: «Запрет удаления»
[![App Platorm](https://img.plantuml.biz/plantuml/png/VP6nIiDG58Rt-nG7NEnIgkrYEbXGEmi-GMfkRMYQbEHcSP8eA5Hm4RUsYADBB8sMnAJG9_ZlA_WadaJ1JdA72p__zv__S3g1CdqLZXmwbevKyjJt1dRFLY8OskxOzCqHzSppuONlXQvrv3cUJplTa_9jEIpPDqD7TJrNdTcNalQQGbIvmi0S1TPweYEaY4bVOuaO6LOwqlU4Pqmnew-Rf-P1MmYxJxkOwokiiD0F-61dJaXBsn89KocImngfWNJP-8Yu9eWCpFGT4s_LW5QZOR2uUTsE9cxmRsXfQ-tN6MGrHwnlgv8neU3Y9VPUDcOZCmLINkEJsLn7zKtMPYnGtbX89v3SQuf4Hp_DNdwtPIkFPtgX9rXpGiP2AHP_i6lPVT7XZu_n3G00
)]()

[//]: # (```plantuml)

[//]: # (@startuml DeleteProhibit)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 13)

[//]: # ()
[//]: # (start)

[//]: # (:Попытка удалить СНО №39;)

[//]: # ()
[//]: # (if &#40;Привязан к Сделке?&#41; then &#40;Да&#41;)

[//]: # (  :Ошибка 400:)

[//]: # (  «СНО №39 привязан к Сделке №42.)

[//]: # (  Сначала отвяжите документ.»;)

[//]: # (  stop)

[//]: # (else &#40;Нет&#41;)

[//]: # (  :Удаление выполнено;)

[//]: # (  stop)

[//]: # (endif)

[//]: # (@enduml)

[//]: # (```)

| Плюсы | Минусы |
|-------|--------|
| Безопасно — пользователь осознанно отвязывает | Лишний шаг для пользователя |
| Нет случайной потери данных | Раздражает если бух точно хочет удалить |
| Предсказуемое поведение | |


## C. Транзитивная привязка (автопоявление) — три подхода

**Ситуация:** Сделка имеет СНО №39. Бухгалтер создаёт Реализацию «на основании СНО №39» (не из Сделки, а из экрана СНО). Должна ли Реализация автоматически появиться в Сделке?

### Подход А: «Система за него»


| Плюсы | Минусы                                                                                    |
|-------|-------------------------------------------------------------------------------------------|
| 0 кликов — максимум удобства | Бух не знает, что произошло                                                               |
| Работает «за кулисами» | Откуда взялась эта Реализация в Сделке?!                                                  |
| | Если ошибся с родителем(parent) — привяжется не туда, **молча**                           |
| | Если слот занят — тихий конфликт, бух не поймёт                                           |
| | Сервис Реализатций трогает Сервис Сделки  — **нарушение границ сервисов** |


### Подход Б: «Предложение вместо система за него» 
[![App Platorm](https://img.plantuml.biz/plantuml/svg/ZLHTInj157tVNt69qAUOQA9G5woApHOV-a4J-jB8CkvEmk0wc-xCfhGYQAnzaagXzAdMzhalQMfQCJI2ls3cB_XBUcSrTZUaKF8Gc7llEMVEkJlBGf98nbi1LEDcamh9Gku4uKjBR3BU8X7PWWtYRJQZCER-QXY44Kmv5VDBTVYqGU90EY6NLVQQmcmvLHJqHKovHnzI8KYJhWIioS6ZNDB8ieWd4J6dtkjzVQ1-gAuQw8xgwzqS406nm1v4aSnZBS8bv9m8EIZtatA3mbIbx9IS-zacGG8QKO-obapwXD7iEENAJBRFfoHmaQBDF9eq-W81xphpbGNBCjmmVS-GsA2-gg7wfKvLLtVq8QWlgc-agZCyxEgtwao_gtCrr1tJUQm-mzMRZ-K5SplM9f8YY6KX4CAX5XkUFAxMe6XaYcATRwCejCDbl1sY4fVvDfGNyb0e57R-GeZ84j4jmfYWAaBLEObbw0QCRuBgGKG37FDTF_JYBOGNoVZeGgMPMTWs0XAs-VaT2yr8KTseHKDiU511iSOhKMmmxazll9eUWTRvKaGRYoFbBV8geRh3_CNqzNrX8LAAV0Qs4_CD-LmfN-T2qfODETAESda8FIzkCOgr1fBIZ3Q4kj6M16H3BIH2sd3vBUqy6e3hD4H_pamcFUFNAMOsKETwtxJCbGeOs8dUnGXx-YY9yL_9BbqES5432Ue48GVw44j3rJCJ1j9C_SQPdsREwFYWkZW1aDcWv-Ou3-fYd78TErDcNw_6jTjpfU9jUhWcnYFN2tqwCghEqNpSTEwDOiGZaxyhmZZoJ5_jwSgZwbfjxLabjuD4QHi1ifdCmcf4pSgO2irsPXo_-dGmoQUZiSiPKz3ZyvJtgd_jlMLHpFL__Jp6zw0poT6aa0UzfovmU0-flwlX-hZSYLAn--RxCLne6_uD3Mz_mYrWx18MFa1MUYdnyrx6Ctn5_m00
)]()

[//]: # ()
[//]: # (```plantuml)

[//]: # (@startuml SuggestionFlow)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 13)

[//]: # (skinparam sequenceMessageAlign center)

[//]: # ()
[//]: # (actor "Бухгалтер" as user)

[//]: # (participant "Frontend" as fe #E3F2FD)

[//]: # (participant "salereceipt" as sr #FFF3E0)

[//]: # (participant "deal_service" as ds #E8F5E9)

[//]: # ()
[//]: # (user -> fe : Создать Реализацию\nот СНО №39)

[//]: # (activate fe)

[//]: # ()
[//]: # (fe -> sr : POST /sales/\n{parent_invoice_id: 39, ...})

[//]: # (activate sr)

[//]: # (sr -> sr : Создать Sale\nauto_link в related_documents)

[//]: # (sr --> fe : 201 {sale_id: 55})

[//]: # (deactivate sr)

[//]: # ()
[//]: # (fe -> ds : GET /deals/find-by-document\n?ref=invoice_payments&id=39)

[//]: # (activate ds)

[//]: # (ds --> fe : 200 {deal_id: 42,\nstep: "avr", occupied: false})

[//]: # (deactivate ds)

[//]: # ()
[//]: # (fe -> user : Toast: «СНО №39 входит в Сделку №42.\nПривязать Реализацию?»)

[//]: # ()
[//]: # (alt Пользователь нажал «Да»)

[//]: # (  user -> fe : [Да, привязать])

[//]: # (  fe -> ds : POST /deals/42/documents\n{step_code: "avr",\nreference_id: 55,\nlink_source: "TRANSITIVE"})

[//]: # (  activate ds)

[//]: # (  ds --> fe : 201 Created)

[//]: # (  deactivate ds)

[//]: # (  fe -> user : ✅ Реализация привязана\nк Сделке №42)

[//]: # ()
[//]: # (else Пользователь нажал «Нет»)

[//]: # (  user -> fe : [Нет, спасибо])

[//]: # (  fe -> user : Реализация создана,\nно не привязана к Сделке)

[//]: # (end)

[//]: # ()
[//]: # (deactivate fe)

[//]: # (@enduml)

[//]: # (```)

Если слот уже занят:

[![App Platorm](https://img.plantuml.biz/plantuml/svg/VL3DIiD04BxlKypTecZiGIYr9s_YeSVImxQ948n9QRONQmzDLJo8WeYU57s3A8a6Q-8hVFCAFecprOE2U9XTPkVxcst5HWzDh0D3xI0oE_t-QE1xxdRawa35Utuuq4EzJwwtgqU1sOf2q_OFF5frr7X94JLwJTmZHuev2hmWvHCKV44VHzVrEl6CftX7pgSeKP4qbM0oGPT86okzfYWiI-41jxYp96U3yCJ7Wij49v763ZDncEELPnQolcOPbp_UaOiJdkKIgoadVFPVBiUnpWlR6vc_2QgqNiAoiUWFtldNFflVSSTIH1t9d7DIeyMEgPm57b5rwP0weds5j4PMuPS3TOKxKHFLyaBN_led
)]()

[//]: # (```plantuml)

[//]: # (@startsalt SlotOccupiedModal)

[//]: # (skinparam defaultFontSize 13)

[//]: # ({+)

[//]: # (  <b>✅ Реализация №55 успешно создана</b>)

[//]: # (  .)

[//]: # (  📎 СНО №39 входит в Сделку №42)

[//]: # (  ⚠️ В Сделке уже есть <b>Реализация №33</b>.)

[//]: # (  Заменить на Реализацию №55?)

[//]: # (  .)

[//]: # (  {)

[//]: # (    [Нет, спасибо] | [  Да, заменить  ])

[//]: # (  })

[//]: # (})

[//]: # (@endsalt)

[//]: # (```)

| Плюсы | Минусы |
|-------|--------|
| Бух **видит** номер Сделки и **подтверждает** | +1 клик (toast/модалка) |
| «Откуда взялось?» — не возникает | Frontend должен знать API `find-by-document` |
| «Почему не появилось?» — не возникает (предложение было) | |
| «Привязалось не туда» — бух видит номер Сделки | |
| Слот занят → явный вопрос «Заменить?» | |
| `salereceipt` **НЕ трогает** deal_documents — границы сервисов сохранены | |

### Подход В: «Вообще без автоматики»
[![App Platorm](https://img.plantuml.biz/plantuml/svg/RPB1JeD048Rl-nIRU6cv6M_sKcFiqOiFOB1W9GMsWUNYgK9g3wqszUH5esz0cf8Y2Bx2p1ivKpKbiI5xsVtdc_-VeHjgCz2HvyfpTH9fvPdQKRu8Xuu_CWFJarTcVpW8LEHRfyfLWJpedV7NK5ZsjHcvkgTyVU7SslBmI8WjLHp34XESIBo36ZQmXXIN64juWmnIA26donJl8ST72JM_lCCBl7QeyBzamPWLBlW2AaYbOM1Ct1BdK41Dhx_bXY5QE8KCnyJOyEMkgi8P-I4dDHIOm2SfgYrbrGfirzIsTMcfVkJPlWxRxOuGljAs39p1ZHQIKMkgAAaVjoTU9WbCPgXRR1WKWbKLy-Xyx4aAkR1zIp9MxEOpeVJic2RmHRRpFySOurn0qMoSyNIUOVqpoPN41qeovd1DLSwg9nmJVae94nvmWumpChWrBVOle-1XbxmJJ3gqJJKINV9D_yat
)]()

[//]: # ()
[//]: # (```plantuml)

[//]: # (@startuml NoAutomation)

[//]: # (skinparam backgroundColor #FEFEFE)

[//]: # (skinparam defaultFontSize 13)

[//]: # ()
[//]: # (start)

[//]: # (:Бух создаёт Реализацию от СНО;)

[//]: # (:Реализация связана **только с СНО**)

[//]: # (&#40;через Связанных документов&#40;related_documents&#41;&#41;;)

[//]: # ()
[//]: # (note right)

[//]: # (  Сделка **не знает** о)

[//]: # (  новой Реализации)

[//]: # (end note)

[//]: # ()
[//]: # (:Бух хочет привязать)

[//]: # (к Сделке;)

[//]: # (:Идёт в экран Сделки;)

[//]: # (:Вручную привязывает)

[//]: # (Реализацию к слоту;)

[//]: # (stop)

[//]: # (@enduml)

[//]: # (```)

| Плюсы | Минусы |
|-------|--------|
| Максимальная простота и предсказуемость | Бух всегда должен помнить: «Надо зайти в Сделку» |
| Нет никакой «магии» | Лишние шаги |
| Минимум разработки | Забыл → документ не в Сделке |


---

## E. Привязка существующего документа — модалка расхождений

**Ситуация:** Бухгалтер привязывает существующий СНО №39 к Сделке №42, но данные в СНО отличаются от Сделки.

[![App Platorm](https://img.plantuml.biz/plantuml/svg/VLBDIW9X5DtFKrneenJbJqI6Y8jerwfD82x6d4AoCNHgaGccKGkbWOWMGPOzmMGE3khOAzpl5No1Ng7ppOpz6CGmmznppptVFMScNJ7Kib5HYmPj5awrye6cxsdRfRnQL2g71VrOBQj7bDVsrPEYiLNIZPt2cKRHk59TL8YIkHJVYXRnkwYpmprXye0j7h53tEL7xj3qyZwU81xAkiysMaEs9ReQIwxaKj1OnZrzUFvmJE8x3BliYXOuF14DgIIksH8teY4kXBa1RdK13o9-uWdQjdodyv_o5drZMC5dTqMJnxWilnLTfqGaGjE6uzUnAAtvjKz_WNWFvzPXpkl38g01rhc2KSS3utCWHck1eQed4meJT_WLbgIQ0m_jMIvoybSc_mq49D7y6flv2ks6_ML7eWsLoToNa09B13cPeirlak3ARCUeN67A_f-jCzn1yXw3hInyPeAq-u1xREE0Vh0RPRtfcfBMzBpyXpu1
)]()

[//]: # (```plantuml)

[//]: # (@startsalt DivergenceModal)

[//]: # (skinparam defaultFontSize 13)

[//]: # ({+)

[//]: # (  <b>Вы привязали СНО №39 к Сделке №42</b>)

[//]: # (  .)

[//]: # (  ⚠️ Данные отличаются:)

[//]: # (  {#)

[//]: # (    Поле     | Сделка      | СНО)

[//]: # (    Сумма    | 18 900 ₸    | 21 600 ₸)

[//]: # (    Товары   | 2 позиции   | 3 позиции)

[//]: # (  })

[//]: # (  .)

[//]: # (  {)

[//]: # (    &#40;&#41; Обновить СНО по Сделке)

[//]: # (    &#40;&#41; Обновить Сделку по СНО)

[//]: # (    &#40;X&#41; Только привязать, ничего не менять)

[//]: # (  })

[//]: # (  .)

[//]: # (  {)

[//]: # (    [Отмена] | [  Подтвердить  ])

[//]: # (  })

[//]: # (})

[//]: # (@endsalt)

[//]: # (```)

**Три варианта поведения при расхождении:**

| Вариант | Описание | Фаза                                 |
|---------|----------|--------------------------------------|
| Только привязать | Ничего не обновляем, просто привязка |                                      |
| Обновить документ по Сделке | Items СНО заменяются данными из Сделки |                                      |
| Обновить Сделку по документу | Items Сделки заменяются данными из СНО |  |


---

## F. Один документ — одна Сделка

[![App Platorm](https://img.plantuml.biz/plantuml/svg/fL9DQzj04BtlhnYKcqXarnzG6re2ZdGA9CKv6inQEpR2yYhihWDj2OIafPT0wAMtjFJSYsdhDCIaXVo2qL_8B-ciqe0BlHN1WcRVU_FcxMnR9usRptBOqxXJfFv4cGixpVIXD7868vbE9wQOQzKhyiB0HXBxRmsXS2pdkKiAxVhPAuGdJI5awXWRqFloh7nBtsX1g_AKbkL90DB2tA8HJ7PPcXrAxI183BDHg-fwZB0HDvD6ilCtIB6p8LEFiXGheB8CV9gquuvGqicHj0Z1Vc7Tn63_nUu3PYI4xmTRpxrm5-XJUKBNzBMye1-qA4_BSw3FT4aVuVxDXsPdeEd65xxJabPqGqjVRZK4Src1EtPXVwz_03NlnjPQZPegqlaCjRC3_ThW60tg58UPwaApimbH51txEB8ZwP3vWYMyq8Y5-l5kt3lm4C7_Mu_wOLXDcYbu1krw65QKH_jXsAfte5VeSPwbBWovAHfJc2xdyyV8KEO6fNevp3CzHHLi3lGChPKJPD3wh52UqHLFIB_M8w7RVsRGhWV7WesjZVAGIPLk5-ulp-7kot_8Hxvsoq_opgyBBO1-yivurXLT--s9xbPYcvU4r_Kt
)]()

Технически Сервис Сделка (`deal_documents`) не запрещает привязку СНО к двум Сделкам. Нужна проверка:

---

