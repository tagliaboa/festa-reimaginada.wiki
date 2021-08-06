Welcome to the festa-reimaginada wiki!
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>List Promgramming Languages</title>
  </head>
  
  
						// lista de sistemas que a ferramenta busca
						
						
  <body>
    <input id="keyword" type="text" />
    <button id="search">
      Buscar
    </button>
    <ul id="list">
      <li>C</li>
      <li>Java</li>
      <li>Objective-C</li>
      <li>C++</li>
      <li>C#</li>
      <li>Basic</li>
      <li>PHP</li>
      <li>Python</li>
      <li>JavaScript</li>
      <li>Transact-SQL</li>
      <li>Visual Basic .NET</li>
      <li>Perl</li>
      <li>Ruby</li>
      <li>Visual Basic</li>
      <li>Delphi/Objective Pascal</li>
      <li>F#</li>
      <li>Pascal</li>
      <li>Swift</li>                      
      <li>MATLAB</li>
      <li>PL/SQL</li>
    </ul>
    <h3>Filtro</h3>
    <div id="filteredList">
    </div>
    <script type="text/javascript">
      function filterByKeyword(filterKeyword) {
	  
	  
							// Seleciona todos os elementos filhos da lista
							
							
        var list = document.querySelector('#list').childNodes
		
		
							// Cria uma nova lista que será usada depois
							
							
        var newFilteredUl = document.createElement('ul')

        try {
		
		
							// Percorre todos os itens da lista
							
							
          for (var i = 0, length = list.length; i < length; i++) { 
		  
		  
							// Verifica o tipo do elemento e se ele não está vazio
							
							
            if (list[i].nodeType != 1 && null != list[i].nextSibling) {
			
			
							// Se o valor passado for igual ao valor do texto que está dentro do elemento
							
							
              if (list[i].nextSibling.innerText == filterKeyword) {
			  
			  
							// Cria um novo item para lista
							
							
                var newLi = document
                  .createElement('li')
				  
				  
							// Cria um elemento do tipo TextNode
							
							
                var newLiText = document
                  .createTextNode(filterKeyword)
				  
				  
							// Insere o novo texto no novo elemento LI
							
							
                newLi.appendChild(newLiText)
              }
            }
          }
		  
		  
							// Insere o elemento recém criado a lista criada no começo da funcão
							
							
        newFilteredUl.appendChild(newLi)
        } catch (e) { 
          console.error(e)
        }
        return newFilteredUl
      }

      var button = document.querySelector('#search')
	  
	  
							// Ao clicar no botão de buscar
							
							
      button.onclick = function() {
        var keyword = document.querySelector('#keyword').value

        var newList = filterByKeyword(keyword)
		
		
						// Insere a nova lista dentro da div
						
						
        document.querySelector('#filteredList').appendChild(newList)
      
font-family:Calibri;
font-size:30px;
line-height:36px;
color:rgb(255,255,255);
text-align:left;
}

#topo {
	background:url(../imagens/topo.png);	
	width:1024px;
	height:190px;
	border-bottom:none;
	margin:auto;
	<form action="">
	
	
					//Campo de busca
					
					
    <input class="Busca-texto" type="text"> 
</form>

<style>
    .Busca-texto{
					//Largura do campo
        width: 200px; 
					//Largura do campo
        height: 35px; 
					//Posição do campo
        float: right; 
        background-image: url('img/ic_search_white_24dp_1x.png'); 
					//posição do icone
					
        background-position: left; 
					//diretório e imagem do icone 		
        background-repeat: no-repeat; 
					//Não repetir o icone <- COLOCA ISSO PELO AMOR DE ODIN
					//Cor do fundo do campo
        background-color: #fff;
					//Cor da borda do campo		
        border: 2px solid #000; 
					//Curvatura da borda nas "quinas"
        border-radius: 4px; 
					//Um espaçamento para n atrapalhar a img
        text-indent: 25px; 
    }
</style>
}

.logo {
	float:left;
	background:url(../imagens/logoc.png);
	width:541px;
	height:133px;
	position:relative;
	margin:40px 0 0 -4px;

}


								//Código HTML Abaixo
								
								
<title>Untitled Document</title>
<link href="css/reset.css" rel="stylesheet" type="text/css" />
<link href="css/estilo.css" rel="stylesheet" type="text/css" />
	</head>


	<body>
	<div id ="topo">
	<div = class="logo"></div>
	</body>
	</html>