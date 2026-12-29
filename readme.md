# Philips Smart LED Light Controller

A Python command-line application for controlling a Philips smart LED bulb over your local network using the `pywizlight` library.

## Features

- Switch the bulb on and off.
- Select predefined colours.
- Set a custom RGB colour.
- Adjust brightness.
- Set colour temperature.
- Activate preset lighting scenes.
- Save and activate favourite colours.
- Display the bulb's current state.
- View the available commands.

## Project structure

Keep these files together in one folder:

```text
Smart_Led_Connect/
├──philips_controller.ipynb
├── philips_controller.py
├── wizconfig.json
├── favorites.json       # Created/updated when favourites are saved
└── README.md
```

## Prerequisites

- Python 3.9 or a compatible version supported by your installed `pywizlight` release.
- A Philips WiZ bulb connected to your local Wi-Fi network.
- Your computer connected to the same network as the bulb.
- The bulb's IP address.
- The UDP signing key used by your WiZ setup.

## 1. Install the dependency

Open PowerShell or Command Prompt in the project directory:

```powershell
python -m pip install pywizlight
```

If you use Anaconda or another Python environment, activate the intended environment first and install the package into that environment.

To check which Python interpreter is being used:

```powershell
python --version
python -m pip show pywizlight
where.exe python
```

## 2. Configure the controller

Create `wizconfig.json` in the same directory as `philips_controller.py`:

```json
{
    "udp_signing_key": "YOUR_UDP_SIGNING_KEY"
}
```

Replace `YOUR_UDP_SIGNING_KEY` with the signing key required by your WiZ setup.

**Security:** Do not publish `wizconfig.json` or share your signing key. Add the configuration file to `.gitignore` if you use Git.

## 3. Set the bulb IP address

Open `philips_controller.py` and update the `BULB_IP` value:

```python
BULB_IP = "192.168.1.101"
```

The address shown is the one in the supplied script. Replace it if your bulb has a different IP address. A DHCP reservation in your router can help keep the address stable.

## 4. Run the controller

In PowerShell, navigate to the project directory and run:

```powershell
python .\philips_controller.py
```

The computer must be able to communicate with the bulb over the local network. Check that the configured IP address is correct and that local network/firewall rules allow the required UDP communication.

## Commands

Enter commands at the `PHILIPS >>` prompt.

| Command | Description | Example |
|---|---|---|
| `on` | Turn the bulb on | `on` |
| `off` | Turn the bulb off | `off` |
| `red` | Set a predefined colour | `red` |
| `green` | Set a predefined colour | `green` |
| `blue` | Set a predefined colour | `blue` |
| `yellow` | Set a predefined colour | `yellow` |
| `purple` | Set a predefined colour | `purple` |
| `orange` | Set a predefined colour | `orange` |
| `pink` | Set a predefined colour | `pink` |
| `cyan` | Set a predefined colour | `cyan` |
| `white` | Set a predefined colour | `white` |
| `color R G B` | Set a custom RGB colour (0–255 per channel) | `color 255 100 50` |
| `brightness N` | Set brightness (1–100) | `brightness 50` |
| `temperature N` | Set colour temperature in Kelvin (2200–6500) | `temperature 4000` |
| `sunset` | Activate the sunset scene | `sunset` |
| `reading` | Activate the reading scene | `reading` |
| `relax` | Activate the relax scene | `relax` |
| `night` | Activate the night scene | `night` |
| `save NAME` | Save a supported predefined colour | `save purple` |
| `favorite NAME` | Activate a saved favourite | `favorite purple` |
| `favorites` | List saved favourites | `favorites` |
| `status` | Request and display the bulb state | `status` |
| `help` | Display command help | `help` |
| `exit` / `quit` | Close the controller | `exit` |

### Supported custom RGB values

Each RGB channel must be an integer from `0` to `255`.

Example:

```text
PHILIPS >> color 255 100 50
```

### Brightness

Brightness must be an integer from `1` to `100`.

Example:

```text
PHILIPS >> brightness 50
```

### Colour temperature

The script accepts values from `2200` to `6500` Kelvin.

Example:

```text
PHILIPS >> temperature 4000
```

The bulb must support the requested lighting feature for the command to work.

## Favourites

Use `save` to store one of the predefined colours:

```text
PHILIPS >> save purple
```

Activate it later:

```text
PHILIPS >> favorite purple
```

The controller stores favourites in `favorites.json` in the project directory. This file is created or updated when a favourite is saved.

## Troubleshooting

| Problem | Checks |
|---|---|
| `can't open file` | Confirm that the terminal is in the project directory and that the script filename is correct. |
| `No module named 'pywizlight'` | Install the package using the same interpreter that runs the script: `python -m pip install pywizlight`. |
| Configuration file not found | Confirm that `wizconfig.json` is beside `philips_controller.py` and that its JSON syntax is valid. |
| `KeyError: 'udp_signing_key'` | Confirm that the JSON property is spelled exactly as `udp_signing_key`. |
| Connection or identification error | Verify the bulb IP, Wi-Fi connectivity, signing key, and local UDP/firewall access. |
| Commands do not change the light | Confirm that the bulb supports the selected feature and inspect the error printed by the controller. |

## Important code note

The supplied `philips_controller.py` currently defines `main()` twice. The second definition replaces the first one, and it attempts to identify the bulb through `light` without first creating the `wizlight` object. As supplied, this can prevent the controller from starting correctly.

Before relying on this README's run instructions, correct the script so that it creates the bulb object before calling `get_bulbtype()`, and keep only one `main()` definition. The README describes the commands and configuration represented in the supplied source; it does not imply that this code issue has already been fixed.

## Security and network notes

- Keep the bulb and computer on a trusted local network.
- Do not expose the bulb's control interface directly to the public internet.
- Keep signing keys and other local configuration secrets out of source control.
- A bulb's IP address can change unless it is reserved in the router.

## Technology

- Python
- `asyncio`
- `pywizlight`
- Philips WiZ smart lighting over the local network


