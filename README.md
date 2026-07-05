# EventHub

A backend API for a simplified event ticketing platform, built with Django and Django REST Framework. Users can browse events, reserve seats, and cancel reservations.

## How to Run

```bash
# 1. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run migrations
python manage.py migrate

# 4. Start the server
python manage.py runserver
```

The API is available at `http://127.0.0.1:8000/api/`.

## Endpoints

### Events — `/api/events/`

| Method | URL | Description |
|---|---|---|
| GET | `/api/events/` | List all events. Supports `?status=` and `?venue=` query params to filter. |
| POST | `/api/events/` | Create a new event. |
| GET | `/api/events/{id}/` | Retrieve a single event. |
| PUT/PATCH | `/api/events/{id}/` | Update an event. |
| DELETE | `/api/events/{id}/` | Delete an event. |

### Reservations — `/api/reservations/`

| Method | URL | Description |
|---|---|---|
| GET | `/api/reservations/` | List all reservations. Supports `?event_id=` to filter by event. |
| POST | `/api/reservations/` | Reserve seats for an event. Deducts `seats_reserved` from the event's `available_seats`. Fails with 400 if the event isn't upcoming/ongoing or if there aren't enough seats. |
| GET | `/api/reservations/{id}/` | Retrieve a single reservation. |
| POST | `/api/reservations/{id}/cancel/` | Cancel a reservation and restore its seats back to the event. |

## Design Decision

**Seat deduction happens inside `ReservationSerializer.create()`, alongside creating the `Reservation` row**, instead of using a separate service layer or signal. Keeping both writes (decrementing `Event.available_seats` and creating the `Reservation`) in one method makes the seat-accounting logic easy to trace in one place, which fits the scope of this assignment. In a production system with many concurrent users, this same block would be wrapped in `transaction.atomic()` (and likely a `select_for_update()` lock on the event row) to prevent two simultaneous requests from both reading a stale `available_seats` value and overbooking the last seat — that's a topic for a later, concurrency-focused iteration.

## Images

**1. Event Creation**
![Event Creation](images/event-post.png)

**2. Reservation Success**
![Reservation Success](images/reservation-success.png)

**3. Overbooking Error**
![Overbooking Error](images/overbooking-error.png)

**4. Cancel Booking**
![Cancel Booking](images/cancel-booking.png)