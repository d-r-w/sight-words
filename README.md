# Unicorn Sight Word Adventure! 🦄✨

A magical, interactive web game designed to help kids learn and practice their sight words. With vibrant colors, fun animations, and exciting rewards, learning becomes an enchanting adventure!

> **Note:** This application was "vibe coded" with minimal steering using Gemini 3 Pro in gemini-cli.

## Features

*   **Customizable Word Lists:** Parents or teachers can easily paste their own list of sight words on the setup screen.
*   **Magical Rewards:** Kids earn prizes for correct answers, which drop into their prize tray.
*   **Streak Mechanics:** Getting multiple words right in a row builds a magic streak, triggering spectacular alicorn animations and mini-celebrations (like "Alicorn Flight", "Clone Stampede", and "Rainbow Nova").
*   **Engaging Audio & Visuals:** Built entirely with web-native technologies—no external audio or image files required! Uses the Web Audio API for fun sound effects and CSS/JS for sparkling animations and confetti.
*   **Simple Controls:** Designed for parents to assist their children.
    *   **Touch Controls:** Big, friendly on-screen buttons.
    *   **Keyboard Controls:** 
        *   `Right Arrow` (✅) - Correct! Moves to the next word and gives a reward.
        *   `Left Arrow` (?) - Help Needed. The word is temporarily pulsed for attention, a prize is given for encouragement, and the word is shuffled back into the deck to try again shortly.
*   **Responsive Design:** Works beautifully on both desktop computers and mobile devices.

## How to Play

1.  Open `sight_words.html` in any modern web browser.
2.  On the setup screen, enter the list of sight words you want to practice (one per line). A default list is provided.
3.  Click "Let's Play! ✨".
4.  A word will appear on the screen. Have the child read the word.
5.  Use the on-screen touch pads or keyboard arrows to mark the attempt as "Correct" or "Help needed".
6.  Enjoy the magical rewards!

## Technical Details

This project is contained entirely within a single `sight_words.html` file, combining HTML, CSS, and JavaScript.

*   **Styling:** Uses vanilla CSS with custom properties and keyframe animations for all the magical effects.
*   **Logic:** Vanilla JavaScript handles game state, word shuffling (Fisher-Yates), and animation triggers.
*   **Audio:** Uses the native `AudioContext` API to generate sound effects procedurally.

## License

This project is open-source and available for anyone to use and modify for educational fun.