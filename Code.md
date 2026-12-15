# Frontend excerpts

[Back to the project](README.md)

These selections come from the original React project. File paths and line numbers refer to that source. Indentation and line endings have been normalized for readability. The portfolio demo includes separate adaptations described below.

## Moving between activity cards

The home page keeps a single index. Moving forward from the last item returns to the first. Adding the array length before taking the remainder lets the previous button wrap from the first item to the last.

`src/pages/Home.js` · Lines 10–22

```jsx
const [currentIndex, setCurrentIndex] = useState(0); // Estado para seguir el índice actual

const handleNext = () => {
  // Incrementa el índice y maneja los límites del array
  setCurrentIndex((prevIndex) => (prevIndex + 1) % descriptionHomeData.length);
};

const handlePrev = () => {
  // Decrementa el índice y maneja los límites del array
  setCurrentIndex((prevIndex) => (prevIndex - 1 + descriptionHomeData.length) % descriptionHomeData.length);
};

const data = descriptionHomeData[currentIndex]; // Obtiene los datos según el índice actual
```

## Passing data to a route card

The routes page has its own index. It passes the current route details and photo folder into the same component for all four routes. The ID serves as the component key.

`src/pages/TouristRoutes.js` · Lines 31–41

```jsx
<RouteCard
  key={data.id}
  id={data.id}
  routeTittle={data.routeTittle}
  presentation={data.presentation}
  routeName={data.routeName}
  image={data.image}

  description={data.description}
  folderName={data.folderName}
/>
```

## Arranging text and images

The card stacks the title, description and photo gallery vertically. The gallery uses a second flex container to lay out the images horizontally.

`src/stylesheets/RouteCard.css` · Lines 67–84

```css
.routeDescriptionContainer {
    width: 800px;
    height: auto;
    margin: 10px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
    padding: 20px;

    box-shadow: 0 0 10px #000;
    border-radius: 10px;


}
```


`src/stylesheets/ImgSlider.css` · Lines 1–25

```css
.slider-container{
    margin: 0 auto;
    overflow-x: hidden;
    width: 100%;

}

.slider{
    display: flex;
    cursor: grab;

}

.item{
    height: 400px;
    min-width: 380px;
    padding: 32px;
}

.item img{
    height: 100%;
    width: 100%;
    border-radius: 10px;
    pointer-events: none;
}
```

## Dragging the gallery

The original implementation uses a Framer Motion strip. Dragging the strip changes the visible photo area without changing the route index.

`src/components/ImgSlider.jsx` · Lines 38–49

```jsx
return (
    <motion.div className='slider-container'>
        <motion.div className="slider" drag='x' dragConstraints={{ right: 0, left: -1900 }}>
            {/* Mapea sobre las imágenes y muestra cada una en el slider */}
            {images.map((image, index) => (
                <motion.div className='item' key={index}>
                    {image && <img src={image} alt="" />}
                </motion.div>
            ))}
        </motion.div>
    </motion.div>
);
```

## Laying out the reservation screen

I used a horizontal flex container to separate the trip details from the visitor information. Inside each panel I stacked the fields vertically. The sample shows the original desktop sizing. The portfolio demo lets the panels stack on narrower screens.

`src/stylesheets/ReservationForm.css` · Lines 19–45

```css
.reservationContainerForm {
    width: auto;
    height: auto;
    margin: 10px;
    display: flex;
    flex-direction: row;
    align-items: center;
    justify-content: center;
    padding: 20px;
    border-radius: 10px;
}

.infoReservationForm,
.infoUserForm {
    width: 500px;
    height: auto;
    margin: 10px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
    box-shadow: 0 0 10px #000;
    border-radius: 10px;
    background-color: rgba(255, 255, 255, 0.8);
    /* Ajusta la opacidad aquí (0.8 es 80%) */
}
```

## What changed in the demo

The original loader requests six numbered JPEGs per folder. In the supplied copy, each activity and the first route have one numbered photo. The other three routes each have four. The original fixed drag range could therefore leave blank space.

The demonstration loads only the supplied photos, measures the available width and limits each gallery to its last visible image. It also adds arrow buttons for visitors who prefer not to drag. The route title and description remain in view as the photos move.
