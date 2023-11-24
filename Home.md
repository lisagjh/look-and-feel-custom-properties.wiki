Welcome to the look-and-feel-custom-properties wiki!

Live Site:
https://lisagjh.github.io/look-and-feel-custom-properties/

# Analyseren

Momenteel worden er alleen custom properties gebruikt voor kleuren, en een transitie. 

```css
:root {
  /* Colors */
  --black: #000;
  --white: #fff;
  --grey: #676767;
  --primary: #e30614;
  --light-grey: #c8c8c8;

  /* Transition ## */
  --tran: all 0.2s ease; }
```


# Ontwerpen/bouwen

Voor deze opdracht heb ik een deel van mijn werk uit de [Living Styleguide](https://github.com/yujing-student/look-and-feel-living-styleguide) gebruikt, namelijk de typografie.
In de code heb ik de volgende custom properties gebruikt:

```css
:root {
  --bigfont: "AvenirBlack", Arial, Helvetica, sans-serif;
  --regularfont: "AvenirMedium", Arial, Helvetica, sans-serif;
  --romanfont: "AvenirRoman", Arial, Helvetica, sans-serif;

  --heading-one: 3rem;
  --heading-two: 2.25rem;
  --heading-three: 1.75rem;
  
  --accent-color: #ec0201;
  --primary-color: #fff;
  --secondary-color: #000;
  --tertiary-color: #969696;
  --extra-color: #565656;

  --spacing-big: 1.4rem;
  --spacing-reg: 0.8rem;
  --spacing-half: 0.4rem;
  --spacing-small: 0.2rem;

  --border-one: 1px solid black;
  --border-radius: 6px;
}
```

Je kunt het ook [hier bekijken in de code](https://github.com/lisagjh/look-and-feel-custom-properties/blob/fa21b1b5458a772119a225bbcf312d86847a24be/style.css#L20-L42) zelf.

## Naamgeving
Voor de naamgeving heb ik de kebab methode gebruikt, met een regular dash.
De variables met 'spacing' gebruik ik voor margin en padding.

Ik heb niet alle properties gebruikt, maar ik ga ze wel toepassen in mijn eigen project.


## Structuur
Ik gebruik over het algemeen deze structuur: 
```
display: flex;
flex-direction: column:
/* andere flex en positie dingen */

background-color: white;

font-family: arial;
font-size: 2rem;
color: black;
/* andere dingen gerelateerd aan kleur en font*/

width: 100vw;
max-width: 2rem
height: 100vh;
max-height: 3rem;
padding: 1rem;
margin: 0.5rem;
/* andere grootte elementen */

border: 1px solid black;
border-radius: 6px;
/* alles gerelateerd aan border*/

en hier al het andere

```


[Voorbeeld:](https://github.com/lisagjh/look-and-feel-custom-properties/blob/fa21b1b5458a772119a225bbcf312d86847a24be/style.css#L125-L131)
```
.heading-example {
  width: 80%;
  padding: var(--spacing-reg);
  margin-bottom: var(--spacing-big);
  border: var(--border-one);
  border-radius: var(--border-radius);
}
```
