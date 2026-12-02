# EX-05---Image-Carousel-in-React-using-hooks
# Ex05 IMAGE CAROUSEL

## Date: 02/12/2026

## NAME : SAMRIN T

## REGITER NO : 212225100042

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM :

## App.jsx:
~~~

import React, { useState, useEffect } from "react";
import "./App.css";

function App() {
  const images = [
    "https://images.unsplash.com/photo-1564349683136-77e08dba1ef7?w=600",
    "https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?w=600",
    "https://images.dog.ceo/breeds/retriever-golden/n02099601_100.jpg",
    "https://images.unsplash.com/photo-1585110396000-c9ffd4e4b308?w=600"
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  // Next Image
  const nextImage = () => {
    setCurrentIndex((currentIndex + 1) % images.length);
  };

  // Previous Image
  const prevImage = () => {
    setCurrentIndex(
      (currentIndex - 1 + images.length) % images.length
    );
  };

  // Auto Rotation
  useEffect(() => {
    const interval = setInterval(() => {
      setCurrentIndex((prevIndex) =>
        (prevIndex + 1) % images.length
      );
    }, 3000);

    return () => clearInterval(interval);
  }, []);

  return (
    <div className="container">
      <h1>🐾 React Image Cute Animals Carousel 🐾</h1>

      <div className="carousel">
        <img
          src={images[currentIndex]}
          alt="Cute Animals"
        />

        <div className="buttons">
          <button onClick={prevImage}>
            Previous
          </button>

          <button onClick={nextImage}>
            Next
          </button>
        </div>

        <p>
          Image {currentIndex + 1} of {images.length}
        </p>
      </div>
    </div>
  );
}

export default App;

~~~

## App.css :
~~~

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f0f0f0;
}

.container {
  text-align: center;
  margin-top: 50px;
}

h1 {
  color: #333;
}

.carousel {
  width: 600px;
  margin: auto;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px gray;
}

.carousel img {
  width: 100%;
  height: 350px;
  object-fit: cover;
  border-radius: 8px;
}

.buttons {
  margin-top: 20px;
}

button {
  padding: 10px 20px;
  margin: 5px;
  background-color: blue;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: darkblue;
}

p {
  font-size: 18px;
  color: #333;
}

~~~


## OUTPUT :
<img width="1600" height="950" alt="image" src="https://github.com/user-attachments/assets/d7ed6ef8-23ac-45dc-ac31-665713a56928" />
<img width="1600" height="947" alt="image" src="https://github.com/user-attachments/assets/c97eece0-7421-4d7b-ab07-42fdd20de6d2" />
<img width="1600" height="947" alt="image" src="https://github.com/user-attachments/assets/73cbfdcc-e388-4ba3-9474-76868fd07c23" />
<img width="1600" height="943" alt="image" src="https://github.com/user-attachments/assets/2d2b5cc4-2782-4f59-9b43-67fb55a2a080" />

## RESULT
The program for creating Image Carousel using React is executed successfully.
