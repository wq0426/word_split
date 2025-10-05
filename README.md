# Phonetic Pronunciation Web Service

This is a Flask web service that provides a pronunciation API using the Alibaba Cloud NLS Speech Synthesizer.

## Setup

1. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Install ffmpeg (required for PCM to WAV/MP3 conversion):
   - On Ubuntu: `sudo apt-get install ffmpeg`
   - On MacOS: `brew install ffmpeg`
   - On Windows: Download from [ffmpeg.org](https://ffmpeg.org/download.html)

3. Set up your environment variables (optional):
   ```
   export NLS_TOKEN=yourToken
   export NLS_APPKEY=yourAppKey
   ```
   
   Alternatively, you can set these directly in the code.

## Running the Service

Run the Flask application:
```
python app.py
```

The service will be available at `http://0.0.0.0:5003`.

## API Usage

### Text-to-Speech Pronunciation

Endpoint: `/pronounce`

Method: `GET`

Parameters:
- `api_id`: API identifier (required)
- `word`: Word to pronounce (required)
- `voice`: Voice to use (optional, default: 'ava')
- `encodeType`: Audio format (optional, default: 'wav')
- `rate`: Speech rate (optional, default: 0)
- `volume`: Volume level (optional, default: 50)
- `effect`: Audio effect (optional, default: 'none')

Available voices:
- `ava`: American female voice (default)
- `luca`: British male voice
- `luna`: British female voice
- `emily`: British female voice
- `eric`: British male voice
- `annie`: American female voice
- `andy`: American male voice
- `abby`: American female voice
- `lydia`: Bilingual (English/Chinese)
- `olivia`: British female voice
- `wendy`: British female voice
- `harry`: British male voice

Available effects:
- `none`: No effect (default)
- `robot`: Robot effect
- `lolita`: Lolita effect
- `lowpass`: Low-pass filter
- `echo`: Echo effect
- `eq`: Equalizer
- `lpfilter`: Low-pass filter
- `hpfilter`: High-pass filter

Request example:
```
curl --location 'http://127.0.0.1:5003/pronounce?api_id=74f92ca5-903d-40eb-9bac-fa574b639f4a&word=book&voice=ava&encodeType=wav&rate=0&volume=50&effect=none'
```

Response example:
```json
{
  "success": true,
  "pcm_url": "http://127.0.0.1:5003/audio/1686123456_a1b2c3d4e5f6.pcm",
  "wav_url": "http://127.0.0.1:5003/audio/1686123456_a1b2c3d4e5f6.wav",
  "mp3_url": null
}
```

### Audio File Access

The generated audio files can be accessed directly via the URLs returned in the API response. Both PCM, WAV, and MP3 formats are available.

Endpoint: `/audio/<filename>`

Method: `GET`

Example:
```
http://127.0.0.1:5003/audio/1686123456_a1b2c3d4e5f6.wav
```

This will stream the audio file.

### Audio Player

The service provides a simple HTML player for WAV and MP3 files.

Endpoint: `/play/<filename>`

Method: `GET`

Example:
```
http://127.0.0.1:5003/play/1686123456_a1b2c3d4e5f6.wav
```

This will open a web page with an audio player that can play the audio file directly in the browser.

## Notes

- The service provides PCM, WAV, and MP3 format audio files.
- WAV and MP3 files can be played directly in web browsers.
- Audio files are stored on the server with unique filenames based on timestamps and UUIDs.
- The service uses the Alibaba Cloud NLS Speech Synthesizer SDK to generate the pronunciation.
- The API supports various voices and audio effects. # word_split
