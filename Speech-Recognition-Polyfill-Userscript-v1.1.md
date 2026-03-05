# Speech Recognition Polyfill - Bug Fixes & Improvements

**Date:** March 4, 2026

## Core Transcription & Stalls

1. **Server Refinement Bug**
   * **Issue:** Quick words were getting immediately cut off as half-words (e.g., "turquoise" becoming "turq").
   * **Fix:** Restored the `_pendingFinal` waiting block in the `stop()` method. The script now properly suspends its teardown sequence and waits for the Cloud Speech server to deliver the final, intelligently corrected spelling before shutting down the WebChannel connection.

2. **The 13-Second Non-Continuous Stall**
   * **Issue:** Single-command dictations (like changing colors on a webpage) would sit frozen for 13 seconds waiting for Google's internal silence timeout to end the session.
   * **Fix:** Built a custom client-side Voice Activity Detection (VAD) watcher inside the local `onaudioprocess` loop that auto-endpoints non-continuous commands after exactly 2.5 seconds (15 frames) of silence, resulting in snappy, instant UI responses.

3. **Transcription Gaps & Lost Words**
   * **Issue:** Chunks of speech were randomly disappearing or being swallowed during session restarts, especially on continuously-listening sites like Speechnotes.
   * **Fix:** Completely rewrote the utterance boundary logic (`sawEOU`) and strict state resets during the `_restartSession()` pipeline to ensure no pending audio frames are dropped and text correctly carries over during background reconnects.

## Connection & Hardware Reliability

4. **Lost Pre-session Audio Buffer**
   * **Issue:** The first word or two of a sentence would often be chopped off if the user's internet was slow to establish the Google Cloud handshakes.
   * **Fix:** Implemented a `_preSessionBuffer` array that actively records and saves your voice *while* the script is still negotiating the WebChannel connection. Once connected, all buffered frames are instantly flushed to the server.

5. **Microphone Device Switching Bug**
   * **Issue:** The polyfill would permanently refuse to record any audio after swapping microphone input devices in browser settings.
   * **Fix:** Hardened the local `MediaRecorder` hook and hardware teardown in `_cleanupMic()` to ensure the `AudioContext` and media tracks completely detach and regenerate fresh upon the next `start()` call.

6. **Google Docs Initialization Crash**
   * **Issue:** Google Docs Voice Typing would silently fail to initialize and throw an "An error occurred" popup because it expected strictly standard W3C properties.
   * **Fix:** Polyfilled the missing `SpeechGrammarList` class and its stub methods (`addFromString()`, `addFromUri()`) so Docs natively accepts the engine and allows the microphone button to be clicked.

## Configuration & API Polish

7. **API Key Exhaustion Loop**
   * **Issue:** The script would enter a chaotic infinite restart loop if it hit the backend 403 `SERVICE_DISABLED` rate limits.
   * **Fix:** The script now safely detects complete key exhaustion, permanently halts dictation, and injects a clean, styled UI notification onto the screen explaining the rate limit.

8. **Centralized Settings & Microphone Idle Timeline**
   * **Issue:** API keys, backup endpoints, and microphone teardown limits were scattered wildly throughout the codebase.
   * **Fix:** Extracted all backend configuration profiles (including a new backup YouTube Voice API endpoint) and the `MIC_IDLE_TIMEOUT_MS` constant cleanly to the top of the file for extreme ease of configuration.

9. **Spam Prevention & Sync Queueing**
   * **Issue:** Blasting hundreds of saved audio frames at Google's server concurrently after a network drop flag would cause immediate IP bans.
   * **Fix:** Hardened the `_drainChunkQueue()` loop to fire chunks sequentially and added stall-detection (`_noopFrameStreak`) to intelligently restart dead sessions instead of spamming payload frames.

10. **Scope Syntax Errors**
    * **Issue:** The script occasionally threw a blocking `Unexpected keyword or identifier` syntax crash.
    * **Fix:** Corrected rogue keyword scoping deep in the nested audio processing playback pipeline.

11. **API Key Rotation & Invalidation**
    * **Issue:** The script failed to properly detect the `API_KEY_INVALID` signals from the Cloud Speech v2 backend and was not rotating backup keys properly when in non-continuous mode.
    * **Fix:** Corrected the protobuf payload parsing to accurately capture key invalidation flags and forcefully cycle through backup API credentials or endpoints upon service rejection.
