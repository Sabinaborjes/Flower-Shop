# Flower-Shop
Asks the user for their favorite color, recommends flowers based on that, and then asks the user for their shipping information to send specified flowers.

print("Welcome to the Flower Shop!")

flowers_by_color = {
    "red": ["Roses", "Tulips", "Geraniums", "Carnations"],
    "pink": ["Peonies", "Cherry Blossoms", "Camellias", "Pink Roses"],
    "yellow": ["Sunflowers", "Daffodils", "Yellow Roses", "Marigolds"],
    "white": ["Daisies", "Lilies", "Hydrangeas", "Gardenias"],
    "purple": ["Lavender", "Irises", "Violets", "Lilacs"],
    "blue": ["Cornflowers", "Bluebells", "Hydrangeas", "Forget-Me-Nots"],
    "orange": ["Marigolds", "Poppies", "Tiger Lilies", "Zinnias"]
}

all_flowers = [
    flower
    for color_flowers in flowers_by_color.values()
    for flower in color_flowers
]

while True:
    wants_recommendations = input(
        "\nWould you like recommendations based on your favorite color? (yes/no): "
    ).strip().lower()

    if wants_recommendations in ("yes", "y"):
        while True:
            favorite_color = input(
                "What is your favorite color? "
            ).strip().lower()

            if favorite_color in flowers_by_color:
                available_flowers = flowers_by_color[favorite_color]
                print(f"\nHere are some {favorite_color} flowers:")
                break
            else:
                print(
                    "Please choose red, pink, yellow, white, purple, blue, or orange."
                )
        break

    if wants_recommendations in ("no", "n"):
        available_flowers = all_flowers
        print("\nPlease choose from our full flower selection:")
        break

    print("Please enter yes or no.")

for number, flower in enumerate(available_flowers, start=1):
    print(f"{number}. {flower}")

while True:
    try:
        choice = int(input("\nChoose a flower by number: "))
        if 1 <= choice <= len(available_flowers):
            selected_flower = available_flowers[choice - 1]
            break
        print("Please choose a number from the displayed list.")
    except ValueError:
        print("Please enter a valid number.")

while True:
    try:
        quantity = int(input(f"How many {selected_flower} would you like? "))
        if quantity > 0:
            break
        print("Please enter at least 1 flower.")
    except ValueError:
        print("Please enter a valid number.")

name = input("\nRecipient's full name: ").strip()
address = input("Shipping address: ").strip()
city = input("City: ").strip()
state = input("State: ").strip()
zip_code = input("ZIP code: ").strip()
phone = input("Phone number: ").strip()
email = input("Email address: ").strip()

is_gift = input("\nIs this order a gift? (yes/no): ").strip().lower()

gift_note = ""
if is_gift in ("yes", "y"):
    gift_note = input("Enter your gift note: ").strip()

print("\n--- Order Summary ---")
print(f"Flower: {selected_flower}")
print(f"Quantity: {quantity}")
print(f"Recipient: {name}")
print(f"Address: {address}, {city}, {state} {zip_code}")
print(f"Phone: {phone}")
print(f"Email: {email}")
print(f"Gift: {'Yes' if is_gift in ('yes', 'y') else 'No'}")

if is_gift in ("yes", "y"):
    print(f"Note: {gift_note if gift_note else 'No note included'}")

print("\nThank you for your order! Your flowers will be shipped within 1–2 business days.")
