- **Sprint Planning:** Get all sprint 3 tickets TESTED and moved to CLOSED and get the following sprint 4 tickets into DONE by the end of sprint:
  - [[US 06.01.01] Create user profile with unique username](https://github.com/CMPUT301F23T08/HouseHomey/issues/20) (antonio2uofa)
  - [[US 05.02.01] Scan item barcode to get description details](https://github.com/CMPUT301F23T08/HouseHomey/issues/12) (Sami-Jagirdar)
  - [[US 05.01.01] Scan item's serial number](https://github.com/CMPUT301F23T08/HouseHomey/issues/11) (ldbonkowski)
  - [[US 04.03.01] Delete photo(s) attached to item](https://github.com/CMPUT301F23T08/HouseHomey/issues/19) (owencooke)
  - [[US 03.04.01] Sort items by tags](https://github.com/CMPUT301F23T08/HouseHomey/issues/17) (antonio2uofa)
  - [[US 03.03.01] Select and apply tags to items](https://github.com/CMPUT301F23T08/HouseHomey/issues/15) (MatthewNeufeld)

- **Sprint Review:** The following user stories were considered DONE by the end of the sprint:
  - [[US 05.01.01] Scan item's serial number](https://github.com/CMPUT301F23T08/HouseHomey/issues/11) (ldbonkowski)
  - [[US 04.03.01] Delete photo(s) attached to item](https://github.com/CMPUT301F23T08/HouseHomey/issues/19) (owencooke)
  - [[US 05.02.01] Scan item barcode to get description details](https://github.com/CMPUT301F23T08/HouseHomey/issues/12) (Sami-Jagirdar)
  - [[US 03.03.01] Select and apply tags to items](https://github.com/CMPUT301F23T08/HouseHomey/issues/15) (MatthewNeufeld) (SEE 1)


- 1a: We are planning to take this story out of DONE because we have decided to restructure the implementation of tags. Instead of having an array of tags linked to an item in the database, we have decided to introduce a tag object, which will be composed of a collection of items that share the tag. This will make our database cleaner, as well as make it easier to implement sorting and filtering of tags.
- 1b: [[US 03.05.01] Create tags filter](https://github.com/CMPUT301F23T08/HouseHomey/issues/18) (jdrco) Will also be impacted by the tag restructure.

- The following user stories will carry over to the next sprint:
  - [[US 06.01.01] Create user profile with unique username](https://github.com/CMPUT301F23T08/HouseHomey/issues/20) (antonio2uofa)
  - [[US 03.04.01] Sort items by tags](https://github.com/CMPUT301F23T08/HouseHomey/issues/17) (antonio2uofa)

- **Thoughts going into final sprint:**
  - We have been bold in our sprint objectives; this is intentional. Our goal is to complete as much dev work as possible before the final sprint with hope to dedicate the majority of sprint 5 to testing, bonus features, enhancements, and final touchups.

