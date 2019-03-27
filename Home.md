# Welcome to the LegoHouse wiki!

This project was released multiple times, once just after it was turned in, and once after having it peer reviewed by two classmates.

### Discussion
This project was made in the week following [Cupcake](https://github.com/Castau/CupCake).  
The purpose of the project is to ensure that we (students) had learned the same required knowledge from the Cupcake project. 

Because of this, the overall design and some parts are straight up ripped from the Cupcake project.

### Project demands (danish)

#### Kundekrav
- Som kunde vil jeg gerne kunne oprette en ordre på et lego hus. ☑  
- Som kunde vil jeg gerne kunne se mine tidligere ordrer, sådan at jeg kan se hvad jeg tidligere har bestilt. ☑  
- Som kunde vil jeg gerne kunne se om min ordre er afsendt. ☑    
- Som kunde vil jeg gerne kunne se styklister for mine tidligere ordrer.☑    

#### Firma krav  
- Det skal være muligt for en ansat at se hvilke ordrer, der er i systemet.☑    
- Det skal være muligt for en ansat at markere en ordre som afsendt.☑    

#### Kvalitetskrav til afleveret system  
- Det færdige system skal ligge som netbeans projekt på github. ☑   
- Det færdige system skal være struktureret efter 3-lags modellen - præsentationslag, forretningslag og datalag.☑    
- Det forventes, at der er en facade mellem præsentations og forretningslag og evt. mellem forretningslaget og datamappers.☑   
- Det forventes, at der IKKE kaldes forretningslogik (eller datamappers) fra JSP siderne.☑    
- Det forventes, at session og requests attributter anvendes korrekt. ☑   
- Vi vil anse det for en fejl, hvis der bruges redirect hvor der burde bruges forward.☑    
- Det forventes at styklisterne ikke gemmes i databasen, men beregnes i forretningslaget. ☑   
- Du skal håndtere exceptions. ☑   

#### Grønne, Gule og Røde krav  
##### Grøn  
- Det forventes, at du opfylder kundekrav 1 & 2. Altså at man kan oprette en ordre og få en stykliste for denne. ☑   
- Kravene til systemets kvalitet, som nævnt ovenfor, skal opfyldes.☑    
- Du skal fange exceptions i servletten.  ☑  
##### Gul  
- Det forventes, at du har kundekrav 4 med. ☑   
- Det forventes også, at du bygger i “forbandt” - at klodserne i lagene er forskudt i forhold til hinanden. ❌  
- Kravene til systemets kvalitet, som nævnt ovenfor, skal opfyldes.  ☑  
- Du skal lave en specialiseret exception, som du kaster fra datalaget og fanger i en servlet.  ☑  
##### Rød  
- Det forventes, at du også har kundekrav 3 med i din løsning.  ☑  
- Det forventes også, at du på den ene langside gør plads til et vindue, og på den anden langside gør plads til en dør❌  
- Kravene til systemets kvalitet, som nævnt ovenfor, skal opfyldes. ☑   
- Det forventes, at du bruger en front-controller som vist i det vedlagte oplæg. ☑   