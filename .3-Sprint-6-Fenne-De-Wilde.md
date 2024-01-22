Fenna de Wilde

Frontend developee werkend bij bakken & baeck (noorde design studio).

De stack:

Projecten gemaakt in nextjs 
Css emotion
Deployment op vercel
Cms sanity
Voor animatie framer motion

Dingen die je altijd wilt toepassen:

Focus state voor keyboard gebruikers
Doe dit door :focus-visible zodat alleen keyboard gebruikers de state kunnen zien


ARIA (accessible rich internet applications)
Aria label deze kan je gebruiken als een button geen toegankelijke naam heeft zoals een kruisje dan weet de schreenreader ook weer waar die naartoe moet

Aria-controlls wordt gebruikt op html bedienings element te kopellen aan een html element die daardoor wordt bestuurd 

Aria-expended laat zien in welke state een element zich bevind

Aria-live communiceert dat er iets veranderd wanneer je een functie maakt

Aria-atomic laat zien hoeveel de schreenreader moet oplezen als er wat veranderd

Carousels toegankelijk maken
De carousel container moet een role=region hebben. Airia roledescription heeft het nodig en een aria-label

De slide moet een role group hebben en een aria-roledescription=slide en een aria label

Als een slide niet zichtbaar is moet je een aria-hidden gebruiken voor een schreenreader en een tabindex -1 zodat je niet vooralsnog verder kunt tabben 

Je moet geen list items gebrukken want dan komdigd de schreenreader aan hoeveel lst items je hebt en weet hij niet wat het huidige list item is

De controls moeten in een role group zitten met aria-label de control moet een aria-disabled true hebben 

Focus guards kunnen helpen met hoe je models kunt gebruiken dit kan je doen via een html dialoog element

Packages hiervoor 
React-focus-lock
React-ariacomponents

Figma plugin voor kleuren contrast 

Regel lengte mag 50 tot 75 tekens bevatten

Alt text is erg belangrijk voor images

Correcte semantiek is erg belangrijk