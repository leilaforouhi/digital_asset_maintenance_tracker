import json
from pathlib import Path
from datetime import datetime, date, timedelta

DATA_FILE = Path("asset_maintenance.json")

CONDITIONS = [
    "excellent",
    "good",
    "fair",
    "poor",
    "out_of_service"
]


def load_data():
    if not DATA_FILE.exists():
        return {"assets": [], "maintenance": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))

        if not isinstance(data, dict):
            raise ValueError("Invalid data structure")

        assets = data.get("assets", [])
        maintenance = data.get("maintenance", [])

        return {
            "assets": assets if isinstance(assets, list) else [],
            "maintenance": (
                maintenance if isinstance(maintenance, list) else []
            )
        }

    except (json.JSONDecodeError, OSError, ValueError):
        print("Warning: Could not load asset data.")
        return {"assets": [], "maintenance": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def next_id(items):
    return max(
        (
            item.get("id", 0)
            for item in items
            if isinstance(item, dict)
            and isinstance(item.get("id"), int)
        ),
        default=0
    ) + 1


def get_asset(data, asset_id):
    return next(
        (
            asset for asset in data["assets"]
            if asset.get("id") == asset_id
        ),
        None
    )


def add_asset(data):
    name = input("Asset name: ").strip()
    category = input("Asset category: ").strip()
    location = input("Asset location: ").strip()

    if not all([name, category, location]):
        print("All asset details are required.")
        return

    serial = input("Serial number: ").strip()

    if serial and any(
        asset.get("serial_number", "").lower() == serial.lower()
        for asset in data["assets"]
    ):
        print("This serial number is already registered.")
        return

    asset = {
        "id": next_id(data["assets"]),
        "name": name,
        "category": category,
        "location": location,
        "serial_number": serial,
        "condition": "good",
        "registered_at": date.today().isoformat()
    }

    data["assets"].append(asset)
    save_data(data)

    print(f"Asset registered successfully. ID: {asset['id']}")


def schedule_maintenance(data):
    try:
        asset_id = int(input("Asset ID: "))
        scheduled_date = datetime.strptime(
            input("Maintenance date (YYYY-MM-DD): ").strip(),
            "%Y-%m-%d"
        ).date()
    except ValueError:
        print("Invalid asset ID or date.")
        return

    asset = get_asset(data, asset_id)

    if not asset:
        print("Asset not found.")
        return

    if scheduled_date < date.today():
        print("Maintenance date cannot be in the past.")
        return

    description = input("Maintenance description: ").strip()
    technician = input("Assigned technician: ").strip()

    if not description or not technician:
        print("Description and technician are required.")
        return

    task = {
        "id": next_id(data["maintenance"]),
        "asset_id": asset_id,
        "asset_name": asset.get("name", "Unknown"),
        "scheduled_date": scheduled_date.isoformat(),
        "description": description,
        "technician": technician,
        "status": "scheduled",
        "completed_date": None
    }

    data["maintenance"].append(task)
    save_data(data)

    print(f"Maintenance scheduled. Task ID: {task['id']}")


def update_condition(data):
    try:
        asset_id = int(input("Asset ID: "))
    except ValueError:
        print("Invalid asset ID.")
        return

    asset = get_asset(data, asset_id)

    if not asset:
        print("Asset not found.")
        return

    print("\nAVAILABLE CONDITIONS")

    for index, condition in enumerate(CONDITIONS, start=1):
        print(f"{index}. {condition}")

    try:
        choice = int(input("Select condition: "))
        if choice < 1 or choice > len(CONDITIONS):
            raise ValueError
    except ValueError:
        print("Invalid condition selection.")
        return

    asset["condition"] = CONDITIONS[choice - 1]
    asset["condition_updated"] = datetime.now().strftime(
        "%Y-%m-%d %H:%M"
    )

    save_data(data)
    print("Asset condition updated.")


def complete_maintenance(data):
    try:
        task_id = int(input("Maintenance task ID: "))
    except ValueError:
        print("Invalid task ID.")
        return

    task = next(
        (
            item for item in data["maintenance"]
            if item.get("id") == task_id
        ),
        None
    )

    if not task:
        print("Maintenance task not found.")
        return

    if task.get("status") == "completed":
        print("This task is already completed.")
        return

    if task.get("status") == "cancelled":
        print("Cancelled tasks cannot be completed.")
        return

    task["status"] = "completed"
    task["completed_date"] = date.today().isoformat()

    save_data(data)
    print("Maintenance task marked as completed.")


def show_assets(data):
    if not data["assets"]:
        print("No assets registered.")
        return

    print("\nREGISTERED ASSETS")

    for asset in data["assets"]:
        print("-" * 40)
        print(f"ID: {asset.get('id')}")
        print(f"Name: {asset.get('name')}")
        print(f"Category: {asset.get('category')}")
        print(f"Location: {asset.get('location')}")
        print(f"Serial number: {asset.get('serial_number')}")
        print(f"Condition: {asset.get('condition')}")


def show_maintenance(data):
    if not data["maintenance"]:
        print("No maintenance activities recorded.")
        return

    print("\nMAINTENANCE SCHEDULE")

    for task in sorted(
        data["maintenance"],
        key=lambda item: item.get("scheduled_date", "")
    ):
        print("-" * 40)
        print(f"Task ID: {task.get('id')}")
        print(f"Asset: {task.get('asset_name')}")
        print(f"Date: {task.get('scheduled_date')}")
        print(f"Description: {task.get('description')}")
        print(f"Technician: {task.get('technician')}")
        print(f"Status: {task.get('status')}")


def upcoming_maintenance(data):
    today = date.today()
    deadline = today + timedelta(days=30)

    upcoming = []

    for task in data["maintenance"]:
        if task.get("status") != "scheduled":
            continue

        try:
            scheduled = date.fromisoformat(task["scheduled_date"])
        except (ValueError, KeyError, TypeError):
            continue

        if today <= scheduled <= deadline:
            upcoming.append((task, scheduled))

    if not upcoming:
        print("No maintenance tasks scheduled in the next 30 days.")
        return

    print("\nUPCOMING MAINTENANCE")

    for task, scheduled in sorted(upcoming, key=lambda item: item[1]):
        days_left = (scheduled - today).days

        print(
            f"Task #{task.get('id')} | "
            f"{task.get('asset_name')} | "
            f"Date: {scheduled} | "
            f"Days remaining: {days_left}"
        )


def main():
    data = load_data()

    while True:
        print("\nDIGITAL ASSET MAINTENANCE TRACKER")
        print("1. Register asset")
        print("2. Schedule maintenance")
        print("3. Update asset condition")
        print("4. Complete maintenance task")
        print("5. View registered assets")
        print("6. View maintenance schedule")
        print("7. View upcoming maintenance")
        print("8. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_asset(data)
        elif choice == "2":
            schedule_maintenance(data)
        elif choice == "3":
            update_condition(data)
        elif choice == "4":
            complete_maintenance(data)
        elif choice == "5":
            show_assets(data)
        elif choice == "6":
            show_maintenance(data)
        elif choice == "7":
            upcoming_maintenance(data)
        elif choice == "8":
            print("Asset maintenance tracker closed.")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
