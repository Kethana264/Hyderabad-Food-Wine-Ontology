# Hyderabad-Food-Wine-Ontology
Food and Wine Ontology using Hyderabad cuisine, OWL, Python and HermiT reasoner.

This is an ontology for food and wine.

## Project Overview

This project aims at designing a Food and Wine Ontology for the Indian cuisine from Hyderabad. It is modeled with OWL ontology as different food items from Hyderabad, wine categories and relations between them and food items.

The aim of the ontology is to show knowledge representation and reasoning with Protégé and the HermiT reasoner. Google Colab uses Python and Owlready2 for processing and executing queries on ontologies.

## Objectives

- Design an ontology of food items of Hyderabad.
Represent food groups and wines.
- Describe the link of dishes and wine to Hyderabad.
- Apply reasoning using the HermiT reasoner.
- Retrieve suitable wine pairings using DL Queries.

## Dataset

The data has a list of food items from Hyderabad and their wine pairings.

Some of the food items included are:

- Hyderabadi Haleem
- Pathar Ka Gosht
- Hyderabadi Kebabs
- Hyderabadi Chicken Biryani
- Hyderabadi Mutton Biryani
- Bagara Baingan
- Khatti Dal
- Lukhmi
- Osmania Biscuit
- Qubani Ka Meetha

## Ontology Components

### Classes

- Food
- HyderabadiDish
- MeatDish
- RiceDish
- VegetarianDish
- Wine
- RedWine
- WhiteWine

### Object Property

`pairsWellWith`

This is what this property is all about: the connection between the food and the right wines.

### Wine Individuals

- CabernetSauvignon
- Shiraz
- Merlot
- PinotNoir
- Chardonnay
- Riesling

## Technologies Used

- Python
- Google Colab
- Owlready2
- Protégé
- OWL
- HermiT Reasoner
- Pandas

## Implementation

Create the Hyderabad food and wine data set.
2. Import the data into Python environment.
3. Develop and import the OWL ontology.
4. Identify classes, individuals and object properties.
6. Run the HermiT reasoner.
6. Run DL Queries and fetch matching items from Hyderabad.

## DL Queries

**Cabernet Sauvignon:**

`HyderabadiDish and (pairsWellWith value CabernetSauvignon)`

**Shiraz:**

`HyderabadiDish and (pairsWellWith value Shiraz)`

## Expected Results

The implementation fetches dishes from Hyderabad with their wine-pairing relation.

The results include:

For Cabernet Sauvignon: Hyderabadi Kebabs, Pathar Ka Gosht.
Shiraz: Haleem, Pathar Ka Gosht, Hyderabadi Mutton Biryani.

## Conclusion

This project shows the application of ontology based knowledge representation and reasoning techniques to the Hyderabad cuisine. Food and wine relationships can be systematically represented and queried using OWL, Protégé, Python and the HermiT reasoner.
