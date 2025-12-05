import datetime
import os

def write_daily_log():
    today = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    log_entry = f"Daily activity logged at: {today}\n"
    
    with open("activity_log.txt", "a") as file:
        file.write(log_entry)

    print("Daily activity recorded successfully.")

if __name__ == "__main__":
    write_daily_log()
