
def bias_variance():
    print("\n===== ASSIGNMENT 1: BIAS & VARIANCE =====\n")

    print("Bias:")
    print("- High bias means the model is too simple.")
    print("- Leads to Underfitting.\n")

    print("Variance:")
    print("- High variance means the model is too complex.")
    print("- Leads to Overfitting.\n")

    print("Best Fit Model:")
    print("- Low Bias + Low Variance")
    print("- Balanced model generalizes well.\n")


def normal_distribution():
    print("\n===== ASSIGNMENT 2: NORMAL DISTRIBUTION =====\n")

    mean = 70
    std = 10

    print(f"Mean (μ) = {mean}")
    print(f"Standard Deviation (σ) = {std}\n")

    print("Empirical Rule (68–95–99.7 Rule):")
    print("68% of data lies between:", mean - std, "and", mean + std)
    print("95% of data lies between:", mean - 2*std, "and", mean + 2*std)
    print("99.7% of data lies between:", mean - 3*std, "and", mean + 3*std)
    print()


def standard_deviation_comparison():
    print("\n===== ASSIGNMENT 3: STANDARD DEVIATION COMPARISON =====\n")

    mean = 55
    sigma_a = 4
    sigma_b = 10
    sigma_c = 15

    print("Mean =", mean)
    print("Sigma A =", sigma_a)
    print("Sigma B =", sigma_b)
    print("Sigma C =", sigma_c)

    best = min(sigma_a, sigma_b, sigma_c)

    print("\nBest Option: Standard Deviation =", best)
    print("Reason: Lower standard deviation means more consistency.\n")


def business_understanding():
    print("\n===== ASSIGNMENT 4: CRICKET TOOLS MANUFACTURING =====\n")

    print("Products:")
    products = [
        "Cricket Bats",
        "Cricket Balls",
        "Pads",
        "Gloves",
        "Helmets",
        "Stumps",
        "Kit Bags"
    ]

    for product in products:
        print("-", product)

    print("\nTarget Customers:")
    print("- Schools")
    print("- Cricket Academies")
    print("- Local Clubs")
    print("- Professional Players")

    print("\nSWOT Analysis:")
    print("Strength: High demand")
    print("Weakness: High competition")
    print("Opportunity: Export growth")
    print("Threat: Low-cost imports\n")


def main():
    while True:
        print("====================================")
        print("  DATA SCIENCE MINI PROJECT MENU")
        print("====================================")
        print("1. Bias & Variance")
        print("2. Normal Distribution")
        print("3. Standard Deviation Comparison")
        print("4. Business Understanding")
        print("5. Exit")

        choice = input("\nEnter your choice (1-5): ")

        if choice == "1":
            bias_variance()
        elif choice == "2":
            normal_distribution()
        elif choice == "3":
            standard_deviation_comparison()
        elif choice == "4":
            business_understanding()
        elif choice == "5":
            print("\nThank you! Exiting program.")
            break
        else:
            print("\nInvalid choice. Please try again.\n")


if __name__ == "__main__":
    main()
