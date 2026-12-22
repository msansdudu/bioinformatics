# Задание 5. Сравнение структур ESMFold и AlphaFold2

## 1. Предсказание структуры

Для одной [последовательности из 100 аминокислот](input/sequence.fasta) в Google Colab получены две модели. Каждая содержит одну цепь A с остатками 1–100.

```fasta
>hw5_row12
MNLGDGLKLETELLDGKTKLILSPYEHKSKISVKMGNKAKIAKCPLRTKTGHILKSTQDTCIGSEKLLQKKPVGSETSQAKGEKNGMTFSSTKDLCKQCI
```

| Предсказатель | Выполненный ноутбук | Предсказанная структура |
|---|---|---|
| ESMFold v1 | [hw5_esmfold.ipynb](notebooks/hw5_esmfold.ipynb) | [esmfold.pdb](alignment/input/esmfold.pdb) |
| AlphaFold2 (ColabFold 1.6.3) | [hw5_alphafold2.ipynb](notebooks/hw5_alphafold2.ipynb) | [alphafold2.pdb](alignment/input/alphafold2.pdb) |

Из пяти предсказаний AlphaFold2 для сравнения выбрана модель 1, занявшая первое место в рейтинге ColabFold (`rank_001`).

## 2. Парное выравнивание в CLICK

[Веб-версия CLICK](https://mspc.bii.a-star.edu.sg/minhn/pairwise.html) сопоставила цепи A двух моделей по атомам Cα и нашла четыре варианта совмещения. Охват показывает долю сопоставленных остатков в цепи. RMSD — среднеквадратичное расстояние между атомами Cα в этих парах.

| № | Пар Cα | Охват | RMSD, ангстремы | Выравнивание | Метрики и пары | Совмещённые структуры |
|---|---:|---:|---:|---|---|---|
| 1 | 17 | 17 % | 1,18 | [PIR](alignment/click/downloads/17979480775611246A-17979480775611246B.1.pir) | [TXT](alignment/click/downloads/17979480775611246A-17979480775611246B.1.txt) | [2 PDB в архиве](alignment/click/downloads/esmfold-alphafold2.1.tar.gz) |
| 2 | 12 | 12 % | 1,38 | [PIR](alignment/click/downloads/17979480775611246A-17979480775611246B.2.pir) | [TXT](alignment/click/downloads/17979480775611246A-17979480775611246B.2.txt) | [2 PDB в архиве](alignment/click/downloads/esmfold-alphafold2.2.tar.gz) |
| 3 | 13 | 13 % | 1,48 | [PIR](alignment/click/downloads/17979480775611246A-17979480775611246B.3.pir) | [TXT](alignment/click/downloads/17979480775611246A-17979480775611246B.3.txt) | [2 PDB в архиве](alignment/click/downloads/esmfold-alphafold2.3.tar.gz) |
| 4 | 10 | 10 % | 1,14 | [PIR](alignment/click/downloads/17979480775611246A-17979480775611246B.4.pir) | [TXT](alignment/click/downloads/17979480775611246A-17979480775611246B.4.txt) | [2 PDB в архиве](alignment/click/downloads/esmfold-alphafold2.4.tar.gz) |

**Наибольший охват у варианта № 1.** CLICK сопоставил остатки 75–91 модели ESMFold с остатками 5–21 модели AlphaFold2. В двух из 17 пар совпал и тип аминокислоты — Gly86/Gly16 и Thr88/Thr18. Вариант № 4 дал наименьший RMSD, но охватил только 10 остатков.

В варианте № 3 в таблице и отчёте TXT учтены все 13 пар. После фильтрации коротких фрагментов в выравнивании PIR остались 9 пар, соответствующих участкам 51–59 и 26–34.

## 3. Визуализация в PyMOL

[Сессия PyMOL](visualization/alignment.pse) содержит три ракурса варианта № 1. **Синим** показана цепь A ESMFold, **оранжевым** — цепь A AlphaFold2.

| Обе модели целиком | Вид после поворота на 90° |
|---|---|
| ![Общий вид совмещения](visualization/alignment_view1.png) | ![Второй ракурс](visualization/alignment_view2.png) |

**Совмещённые фрагменты крупным планом.** Точки обозначают атомы Cα. Подписаны первый и последний остатки каждого фрагмента.

![ESMFold от Ser75 до Ser91 и AlphaFold2 от Asp5 до Ile21](visualization/alignment_view3.png)

## 4. Вывод

Предсказания различаются по общей форме. Модель ESMFold компактнее, а у AlphaFold2 длинный участок цепи выходит за пределы области совмещения. Сходство локальное — самое протяжённое совпадение охватывает **17 % цепи** и приходится на разные участки исходной последовательности.
