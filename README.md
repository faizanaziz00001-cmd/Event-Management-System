# Event-Management-System
Developed a Python-based Event Management System to manage event details, registrations, participant information, scheduling, and records. The project uses Python programming concepts, functions, conditional statements, and data handling to simplify event organization and improve efficiency.


"""
EventHub - Event Management System (Python version)
Plan. Register. Celebrate.

Features (same as the web version):
  * Create events with title, date, venue, category and capacity
  * Register attendees (name + email)
  * Block duplicate emails and registrations for full events
  * Search by title/venue and filter by category
  * Live statistics: total events, upcoming events, total registrations
  * Data saved between runs in a JSON file (replaces localStorage)

Run:  python eventhub.py      (Python 3.8+, no extra packages needed)
"""

import json
import re
import time
from datetime import date, datetime

DATA_FILE = "eventhub_events.json"
CATEGORIES = ["Technical", "Cultural", "Sports", "Workshop"]
EMAIL_PATTERN = re.compile(r"^[^@\s]+@[^@\s]+\.[^@\s]+$")


# ----- Storage helpers -----
def load_events():
    """Load events from disk; fall back to an empty list if missing/corrupted."""
    try:
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)
            return data if isinstance(data, list) else []
    except (OSError, ValueError):
        return []


def save_events(events):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(events, f, indent=2)


events = load_events()


# ----- Input helpers -----
def ask(prompt, required=True):
    while True:
        value = input(prompt).strip()
        if value or not required:
            return value
        print("  This field cannot be empty.")


def ask_date(prompt):
    while True:
        text = ask(prompt)
        try:
            datetime.strptime(text, "%Y-%m-%d")
            return text
        except ValueError:
            print("  Please use the format YYYY-MM-DD (e.g. 2026-12-15).")


def ask_capacity(prompt):
    while True:
        text = ask(prompt)
        if text.isdigit() and int(text) >= 1:
            return int(text)
        print("  Capacity must be a whole number of at least 1.")


def ask_category():
    print("  Categories:", ", ".join(f"{i}. {c}" for i, c in enumerate(CATEGORIES, 1)))
    while True:
        choice = ask("Category number: ")
        if choice.isdigit() and 1 <= int(choice) <= len(CATEGORIES):
            return CATEGORIES[int(choice) - 1]
        print("  Pick a valid category number.")


def find_event(event_id):
    """Always look events up by unique id, never by list position."""
    return next((ev for ev in events if ev["id"] == event_id), None)


def ask_event():
    text = ask("Event ID: ")
    ev = find_event(int(text)) if text.isdigit() else None
    if ev is None:
        print("  No event with that ID.")
    return ev


# ----- Date helper -----
def is_upcoming(date_str):
    """Today's events count as upcoming (compare dates, not times)."""
    return datetime.strptime(date_str, "%Y-%m-%d").date() >= date.today()


# ----- Core actions -----
def create_event():
    print("\n--- Create New Event ---")
    new_event = {
        "id": int(time.time() * 1000),
        "title": ask("Event title: "),
        "date": ask_date("Date (YYYY-MM-DD): "),
        "venue": ask("Venue: "),
        "category": ask_category(),
        "capacity": ask_capacity("Capacity: "),
        "attendees": [],
    }
    events.append(new_event)
    save_events(events)
    print(f"  Event '{new_event['title']}' added (ID {new_event['id']}).")


def delete_event():
    ev = ask_event()
    if ev is None:
        return
    if input(f"Delete '{ev['title']}'? (y/n): ").strip().lower() == "y":
        events.remove(ev)
        save_events(events)
        print("  Event deleted.")


def register_attendee():
    ev = ask_event()
    if ev is None:
        return
    if len(ev["attendees"]) >= ev["capacity"]:
        print("  Sorry, this event is full.")
        return

    print(f"--- Register for {ev['title']} ---")
    name = ask("Your name: ")
    while True:
        email = ask("Your email: ").lower()
        if EMAIL_PATTERN.match(email):
            break
        print("  Please enter a valid email address.")

    if any(a["email"] == email for a in ev["attendees"]):
        print("  This email is already registered for the event.")
        return

    ev["attendees"].append({"name": name, "email": email})
    save_events(events)
    print("  Registration confirmed!")


def show_events():
    print("\n--- Events ---")
    query = input("Search by title/venue (Enter to skip): ").strip().lower()
    print("Filter by category: 0. All, " +
          ", ".join(f"{i}. {c}" for i, c in enumerate(CATEGORIES, 1)))
    choice = input("Category number (Enter for All): ").strip()
    cat = CATEGORIES[int(choice) - 1] if choice.isdigit() and 1 <= int(choice) <= len(CATEGORIES) else "All"

    visible = [
        ev for ev in events
        if (query in ev["title"].lower() or query in ev["venue"].lower())
        and (cat == "All" or ev["category"] == cat)
    ]
    visible.sort(key=lambda ev: ev["date"])  # YYYY-MM-DD sorts correctly as text

    if not visible:
        print("  No events found. Create one first!")
        return

    for ev in visible:
        filled = len(ev["attendees"])
        percent = round(filled / ev["capacity"] * 100)
        bar = "#" * (percent // 10) + "-" * (10 - percent // 10)
        print(f"\n[{ev['category']}] {ev['title']} (ID {ev['id']})")
        print(f"  Date : {ev['date']}")
        print(f"  Venue: {ev['venue']}")
        print(f"  Seats: {filled} / {ev['capacity']}  [{bar}] {percent}%")


def show_attendees():
    ev = ask_event()
    if ev is None:
        return
    print(f"\nAttendees for {ev['title']}:")
    if not ev["attendees"]:
        print("  (none yet)")
    for i, a in enumerate(ev["attendees"], 1):
        print(f"  {i}. {a['name']} <{a['email']}>")


def show_stats():
    total = len(events)
    upcoming = sum(1 for ev in events if is_upcoming(ev["date"]))
    regs = sum(len(ev["attendees"]) for ev in events)
    print("\n========== DASHBOARD ==========")
    print(f"  Total Events : {total}")
    print(f"  Upcoming     : {upcoming}")
    print(f"  Registrations: {regs}")
    print("===============================")


# ----- Main menu -----
MENU = """
EventHub - Plan. Register. Celebrate.
  1. Create event
  2. View / search / filter events
  3. Register for an event
  4. View attendees of an event
  5. Delete event
  0. Exit"""


def main():
    actions = {
        "1": create_event,
        "2": show_events,
        "3": register_attendee,
        "4": show_attendees,
        "5": delete_event,
    }
    while True:
        show_stats()
        print(MENU)
        choice = input("Choose an option: ").strip()
        if choice == "0":
            print("Goodbye!")
            break
        action = actions.get(choice)
        if action:
            action()
        else:
            print("  Invalid option, try again.")


if __name__ == "__main__":
    main()
