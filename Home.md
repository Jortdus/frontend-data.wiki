### (voor gedetailleerde uitleg van de code refereer naar de readme.md) 

# Week 1 
Aan het begin van frontend data heb ik besloten me te richten op een minder ambitieus project maar in plaats hiervan mijn code zo goed mogelijk te krijgen. 

Ik ben vervolgens aan de slag gegaan met de opdracht, een d3 gegenereerde chart te kunnen enteren, updaten met nieuwe data, exiten. 
Echter in D3.js v7 en hoger, is het apart enteren, updaten, exiten en deleten nu makkelijk te coderen met gebruik van join(), dit voert binnen D3 al deze functies uit waardoor je minder code hoeft te gebruiken. 

Om te beginnen moest ik bepalen op welke manier mijn data word gevisualiseerd, je kan een andere dataset gebruiken, waardes weglaten of toevoegen of meer resultaten laten zien. Ik heb besloten om dit laatste te doen.

Na deze keuze moest ik bepalen welke vorm van input ik ging gebruiken. Je kan een simpele integer input gebruiken, een drop down of een slider. Ik heb vervolgens voor het laatste gekozen. 

met oninput kan je elke keer bij een verandering van de input een functie uitvoeren. dit ziet erg zo uit:

```js 
rangeInput.oninput = e => {
    range = rangeInput.value
    updateData(range)
}
```

Hier geef ik de value vanuit de input mee aan de updateData functie. 
In de updateData functie splice ik de opgehaalde data en bepaal op die manier hoeveel waardes ik laat zien in de bar chart. 

```js
    let combinedData = cityValue.slice(0, range ? range : 10)
```

De eerste week heb ik mij dus vooral bezig gehouden met code die weinig of geen betrekking hebben to D3 aangezien ik al de code voor mijn bar chart had vanuit het vorige vak. 

# Week 2

In week 2 ben ik begonnen met het coderen van de D3 chart zelf, het grootste verschil met een statische bar chart is dat er geen aparte functie is die data update. 

Wat je probeert te voorkomen is dat de chart steeds opnieuw word geschreven. In mijn geval word dit wel gedaan bij de X en Y as door de aard van mijn dataset. Echter bij de bars word de code daadwerkelijk ge-update inplaats van het verwijderen en compleet opnieuw drawen van de bars. Dit was wel de grootste opstakel waar ik tegen aan liep tijdens het schrijven van de code. Sommige bars verdwenen en sommige bars bleven staan bij het veranderen van de input waarde. Dit probleem heb ik uiteindelijk weten te verhelpen door het definiëren van de x en y as en de scale functie die hierbij word gebruikt apart van elkaar te coderen. Door dit samen tegelijk uit te voeren werden er bars gedrawed die geen definitie mee kregen vanuit de scale functie en dus niet werden ge-update of weggehaald bij het uitvoeren van de update functie. 

```js
function redraw(compiledData) {

    xScale = d3
        .scaleBand()
        .range([0, width]) // sets range
        .domain(compiledData.map((e) => {
            return e[1]
        })) // adds domain data of city
        .padding(0.2) // adds padding

    xAxis.call(d3.axisBottom(xScale))

    xAxis
        .selectAll("text")
        .attr("transform", "translate(-10,0)rotate(-45)")
        .style("text-anchor", "end") // angles city text to improve visibility

    yScale = d3
        .scaleLinear()
        .domain([0, d3.max(compiledData.map((e) => {
            return e[0]
        }))]) // sets domain from 0 to max value retrieved from dataset
        .range([height, 0])
    yAxis.call(d3.axisLeft(yScale))

    d3.select(".initBar")
        .selectAll("rect") // select rectangle
        .data(compiledData) // send data
        .join("rect") 
        .transition()
        .attr("x", (d) => xScale(d[1])) // define x value
        .attr("y", (d) => yScale(d[0])) // define y value
        .attr("class", "bars") // add class name bars
        .attr("width", xScale.bandwidth()) // define width of bar
        .attr("height", (d) => height - yScale(d[0])) // define height of bar
        .attr("fill", "#FF5733") // add color fill to bar

}
```


Na feedback van vorige week over de wiki van mijn code, waar Robert mij had aangeraden mijn uitleg van code wat ik normaal zou doen bij een overhoring op papier te zetten met code voorbeelden. Deze is dan nu ook te vinden in mijn readme.md 

Uiteindelijk na het klaar hebben van mijn code heb ik nog een laatste stukje toegevoegd, dit zorgt ervoor dat er een seconde word gewacht bij de verandering van de input value, zodat er pas na een seconde bij verandering de chart opnieuw word gemaakt. 

```js
rangeInput.oninput = e => {
    // defines value of input to variable
    range = rangeInput.value

    // This code helps in reducing unnecessary requests to an API or dataset. 
    if (timerHook) {
        clearTimeout(timerHook);
    }
    // whenever a input is detected, before executing the updateDatat function,
    // it will timeout for 1 second so when sliding the range bar it won't execute the function multiple times.
    timerHook = setTimeout(() => updateData(range), 1000);
}
```




