# JuraganSmartphone — Java Desktop Smartphone Store

A group project for an Object-Oriented Programming course: a Java Swing desktop application
that simulates an online smartphone shop, from account registration through product browsing,
cart management, and checkout.

## Features

- Account registration and login stored in local text files.
- Product catalogue with 20 smartphones, images, brands, ratings, and prices.
- Product preview screen with detailed information.
- Shopping cart with totals and item removal.
- Checkout flow with password confirmation and purchase recording.
- Pop-up dialogs for confirmations and feedback.

## Tech stack

- Java 11
- Java Swing and NetBeans GUI Builder
- Maven build configuration
- Text-file persistence under `src/main/java/Databases/`
- `KGradientPanel` and `AbsoluteLayout` runtime libraries

## Team

1. Akbarul Ihsan (2108107010044) — team lead
2. Ridho Ferdiansyah (2108107010039)
3. Fanul Nastia (2108107010029)
4. Arrijalul Khairi (2108107010037)
5. Rahmi Susanti (2008107010092)

Project presentation: <https://youtu.be/t1P37zDe_9o>

## Run

Requirements: JDK 11 or newer and a graphical desktop session.

From this repository root, enter the nested project directory and start the app with the
compiled runtime libraries on the classpath:

```bash
cd JurganSmartphone
java -cp "JurganSmartphone-1.0-SNAPSHOT.jar:target/AbsoluteLayout-RELEASE150.jar:target/KGradientPanel1-SNAPSHOT.jar" main.Main
```

On Windows, use `;` instead of `:` between classpath entries. The app uses relative data
paths such as `src/main/java/Databases/Data_Andro.txt`, so it must be started from the
`JurganSmartphone/` directory.

The repository ships compiled classes and runtime dependencies, so no build step is needed
to try the demo. The source is a NetBeans/Maven project; open the `JurganSmartphone` folder
in NetBeans if you want to modify and rebuild it.

## How the flow works

1. **Login / Register** — create an account or log in with an existing one.
2. **Home** — browse the product catalogue and open a product preview.
3. **PreviewSmartphone** — view the product's name, brand, rating, and price, and add it to
   the cart.
4. **DaftarBelanja** — review cart contents, totals, and proceed to payment.
5. **Pembayaran** — confirm the purchase; a purchase record is appended to
   `RecordPembelian.txt`.

## Project layout

```text
JurganSmartphone/
  src/main/java/
    main/Main.java          application entry point
    GUI/                    Login, Register, Home, Preview, Cart, Payment, PopUp
    Classes/                domain models (Smartphone, Pembeli, Registrasi, etc.)
    Databases/              text data files, product images, fonts, database helper
  target/                   compiled classes and bundled runtime libraries
  JurganSmartphone-1.0-SNAPSHOT.jar
```

## Notes and limitations

- This is a teaching project: user records and passwords are stored as plain text in local
  files, not in a database or credential store. Do not use it for real accounts or payments.
- Product data and purchase records are local files, so the app is single-user and does not
  sync between machines.
