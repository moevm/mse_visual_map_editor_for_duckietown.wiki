## Визуальный редактор карт для симулятора duckietown.  
Кроссплатформенное GUI-приложение для создания и редактирования карт для симулятора среды Duckietown в формате yaml. Построен с ипользованием следующих технологий: 
* Python 3 - Язык программирования
* PyQt5 - Графический кроссплатформенный графический фреймфорк
* YAML – для работ с картами
* Pyinstaller – для сборки одно пакетного приложения

Содержит следующий функционал:
* открытие, отображение и сохранение карт,
* палитра возможных блоков,
* отмена изменений,
* масштабирование карты,
* копирование фрагментов карты
* экспорт карты в png,
* вычисление характеристик карты (протяженность дорог, количество перекрестков, наличие тупиков …),
* вычисление количества необходимых материалов для того, чтобы карту воспроизвести в виде полигона (сколько нужно какой изоленты, блоков, знаков и т.д.).


## Документация
* [Запуск приложения](https://github.com/moevm/mse_visual_map_editor_for_duckietown/blob/master/README.md)
* [Интерфейс программы](https://github.com/moevm/mse_visual_map_editor_for_duckietown/wiki/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B)    
* [Функционал приложения](https://github.com/moevm/mse_visual_map_editor_for_duckietown/wiki/%D0%A4%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%BE%D0%BD%D0%B0%D0%BB)
* [Карты](https://github.com/moevm/mse_visual_map_editor_for_duckietown/wiki/%D0%9E-%D0%BA%D0%B0%D1%80%D1%82%D0%B0%D1%85)
* [Архитектура приложения](https://github.com/moevm/mse_visual_map_editor_for_duckietown/wiki/%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F)
* [Об авторах](https://github.com/moevm/mse_visual_map_editor_for_duckietown/wiki/%D0%9E%D0%B1-%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B0%D1%85)

## Этапы разработки
[Макет интерфейса](https://github.com/moevm/mse_visual_map_editor_for_duckietown/wiki/%D0%9C%D0%B0%D0%BA%D0%B5%D1%82-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81%D0%B0-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B)  
[Результаты 1 итерации](https://drive.google.com/open?id=1fOemSSvLx0lpw8EH7b2v3pgIpHuv5HMa)  
[Результаты 2 итерации](https://drive.google.com/file/d/1HuD4THXAGM-YXcFUOWCs0EwpbrU9ZD6I/view?usp=sharing)  
[Результаты 3 итерации](https://drive.google.com/open?id=1FxXEONkPM8S4SdCio_WSqgaGjdJ0YUxl)