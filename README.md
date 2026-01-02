# Project Title

Smart ingredient matcher (SIM) - Building AI course project

## Summary

SIM is an ai-driven recipe suggestion tool that will help you to save money and reduce food waste. SIM will use TF-IDF to identify which ingredient in a users pantry are most unique and central to a dish. This ensure that if a user have a unique ingredient like saffron, the SIM will give recipes where saffron are key an ingredient and prioritized.

## Background

Many households struggle with food waste because they dont know how to use up specifics leftover ingredient. The SIM will help household with two big challanges today, rising food cost and environmenatl sustainbility. 

In todays tough economic many families struggeling with high grocery prices. By prioritizing the ingredients users already have in their pantry, especially mor expensive and unique ingredient. SIM help them to use these ingredient with other things in you pantry. In this way households maximze their resources and avoid unnecessary trips to the store.

From an enviromental perspective, food waste is a major contributor to greenhouse gas emission. When we throw away a withered vegetable or unsed spice jar, we are not just wasting food. We are wasting water and energy also. SIM tackles this by turning soom to be leftovers inte a planned meal, making it easier for everyone to contribute to a more sustainable planet while their budget intact.

## How is it used?

The user open the app enters the ingredients they currently have in their pantry or fridge, for example saffron. The system use the TF-IDF algorithm to analyze thousands of recipes. It recognizes that saffron is a high value, unique ingrdeint (high IDF score) and prioritizes recipes where it is essentail. The user is presented with a ranked list of recipes that maximize the use of theif specific ingredient, reducing the need to buynew items. The primary audience of SIM are all households that cook at home. But the target group are the budget conscious individuals and those looking to reduce their environmental footprint by minimizing food waste. The SIM will help you choose breakfast, lunch, snacks and dinner, making it helpfull all day long.

## Data sources and AI methods
I will collect recipe data from various well-known food forums. The ingredients that will be prioritized are those with the lowest frequency among the recipes. To identify the most valuable ingredients, I will use various grocery stores as databases. I plan to use a combination of web scraping and API. Web scraping will collect new and unique recipes from different fourms. API will fetch real time pricing data from grocery store database

The project uses TF-IDF. This method identifies unique ingredients, like saffron, by giving them a higher weight than common staples (like salt), ensuring the most relevant recipes are ranked first.

## Challenges
One challange is that the SIM can not know if the ingredient in the users pantry or fridge are fresh or past the expiration date. The SIM does not accunt for nutritional balance or medical dietary, like allergies, yet. 

## What next?
In the future I would like to add a feature where users specify the purpose of the meal. For example, high protein level, low in fat or extra nutritious. I would also like to a system that allow the user to input their specifc deitary preferences. For exempale vegetarian, gluten free or personal taste like if they love pasta. One last thing I would like is if the app coult take a photo of your fridge and identify the ingredients.

## Acknowledgments
The project is inspierd by elemenst of ai - Your Ai Idea.
