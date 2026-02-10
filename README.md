# my hanuai project

## so what was this about

i had to do two big things for this assignment:

1. **task 1**: scape reviews from bestbuy canada and figure out what people think
2. **task 2**: take some messy data and try to make sense of it

## getting started

first i had to get all the python packages i needed. made a requirements.txt file because i learned that lesson the hard way on other projects.

here's what i needed:
```txt
# for scraping websites
selenium>=4.16.0
beautifulsoup4>=4.12.0

# for data work
pandas>=2.0.0
numpy>=1.24.0

# for text stuff
nltk>=3.8.0
transformers>=4.30.0

# for making graphs
matplotlib>=3.7.0
```

## how i set up my folders

```
hanuai/
├── task1_web_scraping/          # my scraping work
├── task2_eda_textmining/       # data analysis
├── reports/                     # what i found out
└── requirements.txt
```

## task 1: the scraping adventure

### what i tried to do
i wanted to get customer reviews from bestbuy. picked airpods pro because they had tons of reviews.

### what went wrong
wow this was harder than i thought:

1. got blocked immediately - they caught my bot in like 5 minutes
2. captchas everywhere - those "im not a robot" things kept popping up
3. had to add random delays or theyd shut me down

### how i made it work
i had to figure out all these anti-scraping things:

```python
# rotate user agents so they cant track me
def get_random_user_agent():
    ua = UserAgent()
    return ua.random

# random delays - so important!
def random_delay():
    delay = random.uniform(2, 5)
    time.sleep(delay)
```

### understanding what people were saying
for sentiment analysis i used a roberta model. but just saying positive or negative wasnt enough - i wanted to know why.

so i built my own system:
- quality issues
- performance problems  
- price concerns
- ease of use stuff

## task 2: the data analysis

### the data i got
i had this operational data with numbers and text fields. and let me tell you - it was messy! missing values everywhere.

### what i found
the analysis showed some clear patterns:
- most problems come from just 3-4 main categories
- there are seasonal patterns in when things break
- some problems tend to happen together

## what i learned

this was actually a lot harder than i thought but i learned:

1. real data is messy - you spend most time cleaning
2. text mining is powerful - You find things numbers wont show
3. communication matters - technical findings are useless if you cant explain them
4. keep trying - My first approaches werent great but they got better

## how to run my stuff

### setup first
1. install requirements:
```bash
pip install -r requirements.txt
```

2. run task 1:
```bash
jupyter notebook task1_web_scraping/scraper.ipynb
```

## my results

### task 1
- managed to scrape a bunch of reviews
- got good accuracy on sentiment
- found main things that make people happy or unhappy

### task 2  
- analyzed a lot of operational records
- found 5 main problem categories
- made recommendations for how to run things better

## final thoughts

this was harder than i expected but i learned a ton:

1. real data is messy - You spend most time cleaning
2. text mining is powerful - You find insights that arent visible in structured data
3. communication matters - Technical findings are only useful if you can explain them well
4. keep trying - My first approaches werent great but they got better with practice

i think the most valuable thing i created was a way to analyze both structured and unstructured data together. the combination gives you way more insight than either approach alone.

---

**how long this took me**: way more hours than i want to admit!  
**hardest part**: definitely the web scraping anti-bot measures  
**proud of**: building a text classification system that actually works on real reviews  
**would i do it again**: yeah but id know what im getting into this time
