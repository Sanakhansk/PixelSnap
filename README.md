## Image Recognition App

-This is a practice project built with Next.js and TensorFlow.js. The application allows users to classify people in two ways:

-Live camera stream – detects and classifies people from the current camera window in real time.

-Image upload – users can upload an image, and the model will classify it directly in the browser.

## Features

-Developed using Next.js for efficient frontend rendering and routing.

-Integrated TensorFlow.js to run machine learning models directly in the browser.

-Real-time camera detection with webcam access for person classification.

-Image upload support to classify static images.

-Fully client-side inference ensuring low latency and privacy (no data sent to external servers).

-Responsive and minimal UI for seamless usage across devices.

## Tech Stack

-Next.js – React framework for server-side rendering and routing.

-TensorFlow.js – Machine learning in the browser.

-HTML5 & CSS3 – UI structure and styling.

-JavaScript (ES6+) – Application logic.

## Installation & Setup

Clone the repository and install dependencies:

git clone <https://github.com/Sanakhansk/PixelSnap>
cd <PixelSnap>
npm install

Run the development server:

npm run dev

Open http://localhost:3000
in your browser.

## Usage

Allow access to your webcam to classify people in real-time.

Or click on Upload Image, select a file, and view classification results.

## Future Improvements

Extend classification to multiple object categories.

Improve accuracy using custom-trained models.

Add support for video uploads and batch processing.
