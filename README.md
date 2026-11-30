# Coffee Shop Order System

A small desktop beverage-ordering application written in plain Java with Swing. The user picks a size and a beverage, enters a quantity, adds the item to the order, and then places the order to see an itemised bill and the total amount to pay (in rupees).

## Screenshots

| Start screen | Customisation prompt |
|---|---|
| ![Start screen](docs/screenshots/start-screen.png) | ![Milk prompt](docs/screenshots/milk-prompt.png) |

| Item added | Order summary |
|---|---|
| ![Item added](docs/screenshots/item-added.png) | ![Order summary](docs/screenshots/order-summary.png) |

## Features

- Choose a size: Small, Medium or Large.
- Choose a beverage: Juice, Water, Tea or Coffee.
- Per-beverage options asked through a dialog when an item is added:
  - Coffee: with or without milk (milk doubles the price).
  - Tea: with or without sugar (sugar adds 25% to the price).
  - Water: with or without ice (ice adds 25% to the price).
  - Juice: Apple, Orange or Pineapple (Orange costs 25% more and Pineapple 50% more than Apple).
- Add several items to one order; the last added item is shown under the buttons.
- Press **Order** to see each line item with its price and the total to pay, then the order is cleared.
- Input validation for the quantity field (must be an integer).

## Tech stack

- Java (core language, no external libraries)
- Swing / AWT for the user interface
- No build tool; the project is a handful of source files in `src/`

## Prerequisites

- A JDK, version 8 or newer (the CI build uses JDK 17).
- A desktop environment, because the application opens a Swing window.

## Build and run

From the repository root:

```bash
# compile
mkdir -p out
javac -d out src/*.java

# run the order screen
java -cp out Label
```

On Windows PowerShell, use `New-Item -ItemType Directory out -Force` for the first step and `javac -d out (Get-ChildItem src\*.java).FullName` to compile.

The entry point of the application is the `Label` class (it contains the Swing window and its `main` method). `App` is a separate placeholder class that only prints "Hello, World!".

You can also open the folder in VS Code or any Java IDE with `src` as the source folder.

## Project structure

```
.
├── src/
│   ├── App.java        # placeholder entry point (prints "Hello, World!")
│   ├── Label.java      # Swing window, event handling and order logic (main entry point)
│   ├── Beverage.java   # base class: size, amount, price
│   ├── Coffee.java     # coffee, optional milk
│   ├── Tea.java        # tea, optional sugar
│   ├── Water.java      # water, optional ice
│   └── Juice.java      # juice, fruit selection
├── docs/screenshots/   # images used in this README
└── .github/workflows/ci.yml   # compiles all sources on every push and pull request
```

## Continuous integration

A GitHub Actions workflow (`.github/workflows/ci.yml`) compiles every source file with `javac` on JDK 17 for each push to `main` and each pull request.

## License

Released under the [MIT License](LICENSE).