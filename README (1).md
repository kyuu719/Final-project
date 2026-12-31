# Students Performance in Exams

## About Me

I am a freshman learning how Python can be used to explore a simple dataset.

## My Question

Is parents' education level related to students' math, reading, and writing scores?

## My Dataset

This practice dataset contains students' math, reading, and writing scores, together with background information such as gender, parental level of education, lunch type, and test preparation course.

Source: Kaggle, "Students Performance in Exams" (spscientist/students-performance-in-exams).

It is used for learning Python and is not intended as a research-quality dataset.

## Python Tools

- Python
- pandas
- matplotlib
- seaborn

## Results

### Figure 1. Distribution of math, reading, and writing scores

![Distribution of scores](images/figure1.png)

The largest group of math scores is around 60–70, while reading and writing peak at around 70–75. Most scores are between about 50 and 85. All three distributions are roughly bell-shaped.

### Figure 2. Scores by parental level of education

![Scores by parental education](images/figure2.png)

Overall, students whose parents have higher education levels tend to score higher, although the increase is not consistent at every level. The master's degree group has the highest median in all three subjects. This shows an association, not proof of cause.

## Code I Can Explain

### 1. Load the data

```python
path = kagglehub.dataset_download("spscientist/students-performance-in-exams")
csv_file = [f for f in os.listdir(path) if f.endswith('.csv')][0]
df = pd.read_csv(os.path.join(path, csv_file))
```

This code downloads the dataset from Kaggle, finds the CSV file, and reads it into a pandas DataFrame called `df`. If this fails, my notebook loads a copy from GitHub instead.

### 2. Plot the math score distribution

```python
sns.histplot(df['math score'], kde=True, ax=axes[0], color='skyblue')
```

This draws a histogram of math scores in the first subplot. The bars show how many students are in each score range, and `kde=True` adds a smooth curve showing the overall shape.

### 3. Compare scores by parental education

```python
sns.boxplot(x='parental level of education', y='math score',
            data=df, order=education_order, ax=axes[0])
```

This draws a box plot of math scores for each parental education level. The line inside each box is the median, the box holds the middle 50% of scores, and the circles are outliers.

## How I Used GenAI

I asked AI how to download data from the internet and analyze it. It helped me learn how to get a dataset into Python and read it as a table. AI also wrote most of the code in this project, so I then worked on understanding what the code does and what the results mean.

## What I Learned

I learned that getting code to run is only the first step. The harder part for me was understanding the meaning of the code and interpreting the figures. In the future, I want to be able to explain each step in my own words and write more of the code myself.

## Notebook

[My Notebook](notebook/students_performance.ipynb)

[Open in Colab](https://colab.research.google.com/drive/1g7jlyq7SYY5ZB-CvoO_h6G2zNrcjr4LL)

## Project Demo Video

[Watch my demo](video/project_demo.mp4)
