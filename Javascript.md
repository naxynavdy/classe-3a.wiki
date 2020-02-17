This is Javascript 1st Lesson

// paragrafo
<div>Realizzazione della lista della spesa</div> //un altro tipo di paragrafo

<button onclick="aggiungi()">AGGIUNGI</button> //tasto

<ul id="listaSpesa">  //fa una lista non numerata
	<li>Pane</li>
	<li>Marmellata</li>
</ul>
<script> //inizio script di javascript per aggiungere prodotto
function aggiungi(){
	var ls = document.getElementById('listaSpesa');
	var oggetto= prompt("Inserisci oggetto")
	ls.innerHTML += '<li>' + oggetto + '</li>'; //aggiunta dei prodotti in lista
	console.log(ls);
}
</script> //finescript