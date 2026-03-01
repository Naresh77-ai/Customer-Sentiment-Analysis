## Problem Statement

Flipkart hosts thousands of customer reviews for products like the iPhone 15 (128GB), making it difficult to manually assess overall customer satisfaction and pinpoint recurring issues or strengths. The goal of this project is to analyze review text at scale to understand public perception, quantify sentiment trends, and extract insights that can support product and customer-experience decisions.

## Solution

This project implements an end-to-end Customer Sentiment Analysis pipeline for iPhone 15 (128GB) reviews scraped from Flipkart:

- Web Scraping: Collects customer reviews from Flipkart and structures them into a usable dataset.

- Text Preprocessing: Cleans raw review text (noise removal, normalization) to improve sentiment scoring reliability.

- Sentiment Analysis (TextBlob): Uses TextBlob to compute sentiment polarity and classify reviews into positive/negative (and optionally neutral) categories.

- Data Export: Saves the processed dataset—including review text and sentiment labels/scores—into a CSV file for reporting and further analysis.

This approach provides a reproducible workflow to convert unstructured review content into measurable sentiment insights.

## Achievement

- Successfully scraped and prepared real-world review data from Flipkart for analysis.

- Built an automated sentiment scoring and classification system using TextBlob.

- Generated a structured, analysis-ready CSV output containing reviews and sentiment results.

- Enabled quick visibility into customer perception and recurring sentiment patterns for the iPhone 15 (128GB).
