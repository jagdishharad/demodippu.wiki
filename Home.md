
#!/bin/bash

# Define services as an array of "service_name:script_path:log_file"
SERVICES=(
    "ServiceA:/path/to/start-serviceA.sh:/path/to/serviceA.log"
    "ServiceB:/path/to/start-serviceB.sh:/path/to/serviceB.log"
    "ServiceC:/path/to/start-serviceC.sh:/path/to/serviceC.log"
)

# Loop through each service
for SERVICE in "${SERVICES[@]}"; do
    # Split the service string into name, script, and log file
    IFS=":" read -r SERVICE_NAME SERVICE_SCRIPT LOG_FILE <<< "$SERVICE"

    # Find and stop the running process for the service
    PID=$(ps -ef | grep "$SERVICE_NAME" | grep -v 'grep' | awk '{print $2}')
    if [ -n "$PID" ]; then
        echo "Stopping $SERVICE_NAME (PID: $PID)..."
        kill -9 "$PID"
    fi

    # Start the service with nohup
    echo "Starting $SERVICE_NAME..."
    nohup bash "$SERVICE_SCRIPT" > "$LOG_FILE" 2>&1 &

    echo "$SERVICE_NAME restarted successfully."
done

# Optional: Log the restart actions
echo "$(date): All services restarted" >> /path/to/restart-log.txt