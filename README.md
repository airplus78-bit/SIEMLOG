# SIEMLOG
SIEM Log Normalization Script

import json
import re
from datetime import datetime

log_file = "raw_logs.txt"
normalized_output = "normalized_logs.json"

pattern = r"(?P<timestamp>\\w+\\s+\\d+\\s[0-9:]+) (?P<host>\\S+) (?P<process>\\S+): (?P<message>.*)"

normalized_logs = []

with open(log_file, "r") as file:
    for line in file:
        match = re.match(pattern, line)
        if match:
            data = match.groupdict()
            data["timestamp"] = str(datetime.strptime(data["timestamp"], "%b %d %H:%M:%S"))
            normalized_logs.append(data)

with open(normalized_output, "w") as out:
    json.dump(normalized_logs, out, indent=4)

print("Normalization complete. Output saved to normalized_logs.json")
