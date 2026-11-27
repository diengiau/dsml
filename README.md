# [DSML] Data Science and Machine Learning for Business

Data Science and Machine Learning (Business Undergradate).

Course No. 301767001

Class 2026 Fall, NCCU, Taipei.

Instructor: Richard Dien Giau Bui

[`Introduction`](#introduction)  | [`Lectures`](#lectures) |
[`FAQ`](#faq) | [`License`](#license)


## Introduction

This is an undergraduate course taught by Richard Dien Giau Bui at the National Chengchi University. Here is the course description, taken from the syllabus:

> This course introduces practical data science and basic machine learning for business students with little technical background.
>
> The first part develops core data skills such as working with data tables, cleaning data, visualization, and reproducible workflows, following the practical approach of **Coding for Economists** book. The second part introduces simple machine learning concepts and business applications in marketing, finance, and operations. The focus is on using data to support decision-making rather than on advanced mathematics or programming.
>
> The class is for undergraduate students with programming skills, basic mathematics, and are curious to learn about how machine learning can be applied for business decision-making.

Please read the full description at [Syllabus website](https://newdoc.nccu.edu.tw/teaschm/1151/schmPrv.jsp-yy=115&smt=1&num=301767&gop=00&s=1.html).

## Lectures

1.  Class Introduction: [md](00_intro.qmd), [html](https://raw.githack.com/diengiau/dsml/main/outputs/00_intro.html)
    -   A reproducible data analysis workflow: [pdf](outputs/reproducible-workflow-lecture.pdf), [pptx](outputs/reproducible-workflow-lecture.pptx)
2.  Data: [md](01_data.qmd), [html](https://raw.githack.com/diengiau/dsml/main/outputs/01_data.html)
3.  Dataframe: [md](02_dataframe.qmd), [html](https://raw.githack.com/diengiau/dsml/main/outputs/02_dataframe.html)
4.  Practice clean data frame
5.  Visualization
    -   Data Visualization with ggplot2: [html](https://raw.githack.com/diengiau/dsml/main/outputs/data-viz.html)
    -   Dashboard by quarto: [md](07_dashboard.qmd)
    -   Dashboard example: [md](dashboard-example.qmd), [html](https://raw.githack.com/diengiau/dsml/main/outputs/dashboard-example.html)
6.  Statistical tests: we learnt 3 common tests for [one numeric var](04_test01_oneY.qmd), [two numeric variables](05_test02_numYnumX.qmd), and [how to check the regression assumption and results](06_test03_reg_diagnostics_tidy.qmd)
7.  Git
8. Publish/deployment reports: [tutor link](https://app.notion.com/p/buidiengiau/How-to-publish-dashboard-to-Github-Page-40b4443c5a5a80da8d1fea41cead21f1?source=copy_link)
9.  Database: [md](database101.qmd)
10.  Introduction to machine learning: [pdf](https://raw.githack.com/diengiau/dsml/main/Ch2_Statistical_Learning.pdf)

[Game 1](https://claude.ai/artifact/E2Dg8hakF1eCjeaAC2bTUR)

11. Regressions: [pdf](https://raw.githack.com/diengiau/dsml/main/Ch3_Linear_Regression.pdf), [Lab md](Ch3-linreg-lab.qmd)
    - Extension 1: calculate RSE manually [Lab md](Ch3-linreg-lab_Extension1.qmd)
    - Extension 2: resampling [Lab md](Ch5-resample-lab.qmd)
12. Classification: [pdf](https://raw.githack.com/diengiau/dsml/main/Ch4_Classification.pdf), [Lab md](Ch4-classification-lab.qmd)

[Recorded Video](https://www.dropbox.com/scl/fi/mbxhlqvag4n3bjgu8x8j6/Make-up-Week-14-Classifications-20261127_092415-Meeting-Recording.mp4?rlkey=wh0upp50w98ywr7a7fvhrxb0e&st=chncvblx&dl=0)

## FAQ

1. Which packages to install for this class?

Please install the packages by running file `scripts/requirements.R`. Simply run `source(scripts/requirements.R)` in console.



## License

The material in this repository is made available under the [MIT license](http://opensource.org/licenses/mit-license.php).
