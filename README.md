# CareAttend

CareAttend is a machine learning portfolio project that explores whether
information available at booking can help estimate the likelihood that
a patient will miss an outpatient appointment.

## Dataset

This project uses the [Medical Appointment No Shows dataset](https://www.kaggle.com/datasets/joniarroba/noshowappointments/data)
published by Joni Hoppen on Kaggle. Download the CSV and place it in `data/raw/`.

Each row represents an appointment. In the `No-show` column, `Yes` means
the patient missed the appointment and `No` means the patient attended.

## Planned approach

- Inspect the data and calculate the time between booking and the visit.
- Start with features available at booking, such as age, booking lead time,
  and the appointment day of the week.
- Compare logistic regression with a simple baseline using precision and
  recall for the no-show class.
- Build a small Streamlit demo using fictional appointments after the
  notebook and evaluation are complete.

## Project status

In planning. This project is for portfolio and educational use.
