# PHANTOM MARK-I

An advanced AI assistant with voice recognition capabilities, designed to provide a seamless conversational experience through a graphical user interface.

## Features

- **Voice Interaction**: Natural language processing with speech-to-text capabilities
- **GUI Interface**: User-friendly graphical interface for easy interaction
- **Customizable Voice**: Modify voice settings in `voice_player.py`
- **Flexible STT**: Choose between Vosk or speech_recognition engines in `speech_to_text.py`
- **Personalization**: Customize the interface by replacing `face.png` with your own design
- **API Integration**: Configure your API key in the `.env` file

## Getting Started

1. Clone this repository
2. Install required dependencies
3. Add your API key to `.env` file
4. Run the application with `python main.py`
 
## Project Structure

- `main.py` - Main application entry point
- `groq_ai.py` - AI processing and response handling
- `speech_to_text.py` - Speech recognition functionality
- `voice_player.py` - Text-to-speech and audio output
- `aircraft_module.py` - Specialized aircraft-related functionality
- `download_vosk_model.py` - Vosk model downloader
- `vosk-model-small-en-us/` - Local speech recognition model

## Customization

- Modify prompts and behavior in `groq_ai.py`
- Adjust voice settings in `voice_player.py`
- Change speech recognition engine in `speech_to_text.py`
- Personalize the interface by replacing `face.png`

## Requirements

- Python 3.8+
- Required Python packages (see requirements.txt)
- API key for chosen AI service
- Audio input/output capabilities

## Author

Created by Udit Prasad

## License

This project is licensed under the MIT License.
