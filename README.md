# Add-error-handling-for-API-requests

try:
    data = requests.get(url, params=params)
    data.raise_for_status()
except Exception as e:
    print(e)
