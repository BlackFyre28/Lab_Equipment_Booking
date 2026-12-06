# Lab Equipment Booking App

A Gradio app for the engineering lab front desk. A technician starts a booking for a student or a researcher, adds instrument bookings, and then sees a receipt and a chart of the hours booked per instrument.

**Course:** Programming and Problem-Solving (DBT7286), Symbiosis International University Dubai
**Instructor:** Dr. C. Komathi Jeyakaran
**Author:** Roish Joseph (PNR: ______)

## What it does

- **Start booking:** opens an empty booking for a user ID and user type (Student or Researcher).
- **Add booking:** adds one instrument and a number of hours. Invalid entries show an error pop-up and nothing is added.
- **Show summary:** shows a receipt (subtotal, discount, VAT and total in AED) and a usage chart.

### Billing rules

| Item | Rule |
|---|---|
| Rates (AED per hour) | Oscilloscope 20, 3D Printer 35, Spectrum Analyser 50, Soldering Station 10 |
| Hours per booking | Above 0 and at most 8 |
| Discount | Students: none. Researchers: 20% when the subtotal is AED 200 or more |
| VAT | 5% of the amount after the discount |

## Required packages

| Package | Notes |
|---|---|
| `gradio` (version 6) | The only package to install |
| `math` | Built into Python, nothing to install |

Python 3.10 or newer is recommended. The notebook was run in Google Colab.

## Launch steps

### In Google Colab (recommended)

1. Open `Lab_Equipment_Booking.ipynb` in Google Colab (upload it with **File, then Upload notebook**).
2. If Gradio is not installed, run `%pip install "gradio>=6,<7"` in a cell first.
3. Run the cells from top to bottom: the core code cell, the test log cell, then the Gradio cell.
4. The Gradio cell prints a `https://....gradio.live` link. Open it in a new browser tab to use the app. The link works only while the cell is running.

### On your own computer

1. Install the package: `pip install -r requirements.txt`
2. Open the notebook in Jupyter or VS Code and run the cells from top to bottom.
3. Open the local link that the Gradio cell prints (usually `http://127.0.0.1:7860`).

## Sample inputs for the demonstration

### 1. A successful task

| Step | Enter | Click |
|---|---|---|
| 1 | User ID `S101`, user type **Researcher** | Start booking |
| 2 | Instrument `Oscilloscope`, hours `5` | Add booking |
| 3 | Instrument `3D Printer`, hours `4` | Add booking |
| 4 | | Show summary |

**Expected:** subtotal AED 240.00, discount AED 48.00, VAT AED 9.60, total **AED 201.60**. The chart shows 5 hours for the Oscilloscope and 4 hours for the 3D Printer.

### 2. A corrected input

| Step | Enter | Click | Expected |
|---|---|---|---|
| 1 | Instrument `Oscilloscope`, hours `five` | Add booking | Error pop-up: "Enter a numeric number of hours". The table is unchanged. |
| 2 | Change the hours to `5` | Add booking | One row is added to the Bookings table. |

### 3. A Student example

User ID `H808`, user type **Student**, with 3D Printer 5 h, Oscilloscope 2 h, Spectrum Analyser 6 h and Soldering Station 8 h gives subtotal AED 595.00, discount AED 0.00, VAT AED 29.75 and total **AED 624.75**.

## Validation messages

| Input | Problem | Message |
|---|---|---|
| User ID | Blank | Enter a user ID |
| Instrument | Blank | Enter an instrument name |
| Instrument | Not in the catalogue | Instrument not found. Choose from the catalogue |
| Hours | Not a number | Enter a numeric number of hours |
| Hours | Zero, negative, above 8, infinite | Hours must be above 0 and at most 8 |
| Show summary | No bookings | Add a booking first |

## Code structure

- `LabBooking`: base class. Stores the user ID and bookings, and has `find_instrument()`, `add_booking()`, `calc_subtotal()`, `discount()`, `calc_bill()` and `display_receipt()`.
- `ResearcherBooking`: subclass of `LabBooking`. Overrides `discount()` to give 20% off at a subtotal of AED 200 or more.
- Helper functions: `hours()`, `usage_chart_text()` and `make_booking()`.
- Gradio callbacks, one per button: `start_booking()`, `add_entry()` and `show_summary()`.

## Testing

The test log cell checks normal, boundary and invalid inputs, including the AED 200 discount boundary, the 8-hour limit, and an invalid entry ("five") that is corrected ("5").

## Screenshot

Add `screenshot.png` to the repository and show it here:

```
![Lab Equipment Booking screen](screenshot.png)
```

## Use of AI tools

Claude (Anthropic) was used to help plan the project, draft code and tests, and explain errors. The code was run and tested in Google Colab before submission. See the final report for details.
