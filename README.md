# Fake-News-Headline-Generator
# 1- import the random module
import random

# 2- create subjects
subjects = [
    "Shahrukh Khan",
    "Virat Kohli",
    "A Mumbai Cat",
    "Prime Minister Modi",
    "A Group of Monkeys",
    "A Group of Grapes Like Buffalo",
    "Anil Kapoor",
    "Auto Rickshaw Driver from Delhi",
]

actions = [
    "launches",
    "cancels her Camels Ride",
    "Dog want to eat Moon",
    "Dances with Noora",
    "celebrates her minus 10 birthday",
    "eats Jupiter",
]

places_or_things = [
    "at Red Fort",
    "at Taj Hotel",
    "at Ganga Ghat",
    "during IPL Match",
    "at Indian influencers gathering",
    "Ambani Houses Pain with",
    "inside parliament",
]

# 3- start the headline generation loop
while True:
    subject = random.choice(subjects)
    action = random.choice(actions)
    place_or_thing = random.choice(places_or_things)

    headline = f"BREAKING NEWS: {subject} {action} {place_or_thing}"
    print("\n" + headline)

    user_input = input("\nDo you want another headline? (yes/no): ").strip().lower()
    if user_input == "no":
        break

# print goodbye message
print("\nThanks for using the Fake News Headline Generator. Have a fun day!")
