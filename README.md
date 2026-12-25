# Shoe Size Finder AI

Building AI course project

## Summary

Shoe Size Finder AI helps people find their correct shoe size from a simple photo of their foot placed on an A4 sheet. It reduces wrong-size orders, returns, and foot pain caused by ill-fitting shoes.

## Background

Many people buy shoes online and choose the wrong size because every brand fits differently. As a footwear designer, I see this problem daily. Wrong size causes returns for sellers and discomfort for buyers.

* Online shoe returns due to wrong size
* Different sizing in different brands
* People do not know how to measure their foot correctly

## How is it used?

The user places their foot on an A4 sheet, takes a photo from above with a phone, and uploads it. The AI detects the foot outline, measures length and width using the A4 sheet as reference, and recommends the correct UK, US, and EU shoe size.

## Data sources and AI methods

Data will be collected from volunteers with their permission: foot photos on A4 sheets with known shoe sizes. A neural network for image segmentation will detect the foot outline, and a regression model will predict foot length and width.

## Challenges

The project will not solve medical foot problems. Photos must be taken in good light. User photos are private data and must be deleted after measurement unless the user gives permission.

## What next?

The project can grow into a size recommendation tool for online shoe stores, helping brands reduce returns. I would need help with app development and a larger dataset to move forward.

## Acknowledgments

* Building AI course by Reaktor Innovations and University of Helsinki
* My experience as a footwear designer
