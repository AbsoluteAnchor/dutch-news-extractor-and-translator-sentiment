[Dutch News Extractor And Translator Sentiment](https://apify.com/lis.vrijsen/dutch-news-extractor-and-translator-sentiment?fpr=data)

## News extractor and translator

This Actor extracts the latest news articles from Nederlandse Omroep Stichting's website NOS.nl from selected categories, translates key text to English, and performs sentiment analysis.
The Actor collects articles from the following NOS sections:

- Binnenland (Domestic)
- Buitenland (International)
- Economie (Economy)
- Politiek (Politics)

For each article, the Actor extracts title, subtile and translates it to English, and generates a sentiment score to help quickly understand the tone of the news.

## Features

📰 Scrapes the latest articles from NOS.nl

🌍 Translates Dutch titles and subtitles into English

😊 Performs sentiment analysis on the translated text

📊 Outputs structured data suitable for analysis or dashboards

⚡ Can be run automatically on the Apify platform or via API

## Use Cases

This Actor is useful for:

- Media monitoring
- Sentiment tracking of Dutch news
- Building dashboards for international audiences

## limitations

The Actor depends on the structure of NOS.nl pages. If the website layout changes, scraping logic may need to be updated.
Sentiment analysis is based on automated models and may not perfectly capture nuance.

## Sentiment analysis

The Actor uses a sentiment analysis model and the raw output can be found in the dataset under `prediction`.
The Actor, based on certain words, will either boost or decrease the score. This score can be found under `scoreAdjusted`.
The adjusted score gets mapped to stars from 1-5. 1 being very negative and 5 being very positive. 3 Stars is a neutral score.