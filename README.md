# Deep Learning School

Мои учебные работы по машинному обучению и компьютерному зрению в Школе глубокого обучения ФПМИ МФТИ. В ноутбуках есть код, графики и выводы экспериментов.

## Работы

| Работа | Что внутри |
| --- | --- |
| [1. Game of Thrones](Homework1/Game-of-Thrones.ipynb) | Анализ табличных данных и классификация персонажей |
| [2. Линейные модели](Homework2/hw_2_linear_models.ipynb) | Градиентный спуск, логистическая регрессия и elastic net на бинарном MNIST |
| [3. Отток клиентов](Homework3/churn.ipynb) | Анализ данных, сравнение линейных моделей и градиентного бустинга |
| [4. Полносвязные и свёрточные сети](Homework4/hw_4_conv_cnn.ipynb) | Модели PyTorch для moons и MNIST |
| [5. Классификация персонажей «Симпсонов»](Homework5/hw_5_simpsons%20%281%29.ipynb) | Обучение классификаторов изображений и ансамбль для Kaggle |
| [6. Сегментация кожи на PH²](Homework6/hw_6_semantic_segmentation.ipynb) | SegNet, U-Net и сравнение функций потерь |
| [7. Детекция объектов](Homework7/homework_detection%281%29.ipynb) | Детектор для кадров Halo Infinite, сравнение DIoU, CIoU и способов назначения меток |
| [8. Автоэнкодеры](Homework8/hw_7_autoencoders.ipynb) | Реконструкция, VAE, CVAE, удаление шума и поиск похожих изображений |
| 9. Генеративные модели | [GAN на фотографиях лиц](Homework9/homework_8_gans_part_1%284%29.ipynb), [WGAN-GP на аниме-лицах](Homework9/WGAN_GP_hw_v2%20%281%29.ipynb), [редактирование портрета через StyleCLIP](Homework9/homework_8_gans_part_2%282%29.ipynb) |

### Пример из работы 9

Редактирование портрета по запросу `a person with green hair`. Оптимизация латента StyleGAN2 изменила цвет волос, сохранив узнаваемые черты лица. Часть фона тоже приобрела зелёный оттенок.

![StyleCLIP до и после редактирования по запросу a person with green hair](assets/styleclip-before-after.png)

## Запуск

В **Google Colab** откройте нужный `.ipynb` и выполните ячейки сверху вниз. Для обучения свёрточных сетей и работы со StyleGAN2 выберите GPU. Ячейки подготовки данных и установки дополнительных библиотек находятся в соответствующих ноутбуках.

Для **локального Jupyter** можно установить базовые зависимости через [uv](https://docs.astral.sh/uv/).

```bash
uv sync --locked --inexact
uv run python -m ipykernel install --user --name dls --display-name "Python (DLS)"
```

В Jupyter или VS Code выберите ядро **Python (DLS)**. Относительные пути в первых трёх работах считаются от папки ноутбука. Работы с командами Google Drive и путями `/content` удобнее запускать в Colab.

- **Homework1.** Ячейка с `gdown` скачивает `game_of_thrones_train.csv` и `game_of_thrones_test.csv` рядом с ноутбуком.
- **Homework2.** Поместите `train_hw2.csv` в `Homework2/data/`.
- **Homework3.** Поместите `churn_train.csv`, `churn_test.csv` и `submission.csv` в `Homework3/data/`. Ссылки на данные есть в ноутбуке.
- **Homework4–9.** Источники данных и весов указаны в самих ноутбуках. Некоторые скачивания требуют доступа к Kaggle или Google Drive.

Шаблоны заданий и ссылки на исходные материалы указаны в ноутбуках. Датасеты и веса моделей загружаются отдельно.
