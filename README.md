<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Pallet Design Tool</title>
  <style>
    body {
      font-family: sans-serif;
      margin: 20px;
    }
    .container {
      max-width: 600px;
      margin: auto;
    }
    label {
      display: block;
      margin-top: 10px;
    }
    input, select {
      width: 100%;
      padding: 8px;
      margin-top: 4px;
    }
    #pallet-visual {
      margin-top: 20px;
      border: 1px solid #ccc;
      height: 300px;
      position: relative;
      background: #f9f9f9;
    }
    .deck-board, .bottom-board, .stringer {
      position: absolute;
      text-align: center;
      font-size: 10px;
      color: white;
      line-height: 20px;
    }
    .deck-board {
      background-color: red;
      height: 20px;
    }
    .bottom-board {
      background-color: green;
      height: 20px;
    }
    .stringer {
      background-color: blue;
      width: 20px;
    }
    #output {
      margin-top: 20px;
      white-space: pre-wrap;
      background: #f4f4f4;
      padding: 10px;
      border: 1px solid #ccc;
    }
    button {
      padding: 10px 15px;
      margin-top: 15px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Pallet Design Tool</h1>

    <label for="length">Pallet Length (inches)</label>
    <input type="number" id="length" min="1" step="0.001" value="48">

    <label for="width">Pallet Width (inches)</label>
    <input type="number" id="width" min="1" step="0.001" value="40">

    <label for="boards">Top Deck Boards</label>
    <input type="number" id="boards" min="1" value="7">

    <label for="bottomBoards">Bottom Deck Boards</label>
    <input type="number" id="bottomBoards" min="0" value="5">

    <label for="species">Wood Species</label>
    <select id="species">
      <option value="poplar">Poplar</option>
      <option value="oak">Oak</option>
      <option value="gum">Gum</option>
      <option value="pine">Pine</option>
      <option value="hickory">Hickory</option>
    </select>

    <label for="boardWidth">Board Width (inches)</label>
    <input type="number" id="boardWidth" step="0.001" value="3.5">

    <label for="thickness">Board Thickness (inches)</label>
    <input type="number" id="thickness" step="0.001" value="0.75">

    <label for="stringers">Number of Stringers</label>
    <input type="number" id="stringers" min="1" value="3">

    <label for="stringerWidth">Stringer Width (inches)</label>
    <input type="number" id="stringerWidth" step="0.001" value="3.5">

    <label for="stringerThickness">Stringer Thickness (inches)</label>
    <input type="number" id="stringerThickness" step="0.001" value="1.5">

    <label for="notched">Are Stringers Notched?</label>
    <select id="notched">
      <option value="yes">Yes</option>
      <option value="no" selected>No</option>
    </select>

    <label for="stringerBdftCost">Stringer Cost ($/bdft)</label>
    <input type="number" id="stringerBdftCost" step="0.01" value="2.00">

    <label for="notchCost">Extra Cost per Notched Stringer ($)</label>
    <input type="number" id="notchCost" step="0.01" value="0.50">

    <label for="priceBdft">Deck Board Cost ($/bdft)</label>
    <input type="number" id="priceBdft" step="0.01" value="2.00">

    <label for="nailsPerBoard">Nails per Deck Board</label>
    <input type="number" id="nailsPerBoard" min="1" value="6">

    <label for="nailCost">Nail Cost ($ per nail)</label>
    <input type="number" id="nailCost" step="0.01" value="0.01">

    <label for="laborCost">Labor Cost ($ per pallet)</label>
    <input type="number" id="laborCost" step="0.01" value="1.50">

    <label for="treatmentCost">Treatment Cost ($ per pallet)</label>
    <input type="number" id="treatmentCost" step="0.01" value="0.50">

    <label for="brandingCost">Branding/Stamping Cost ($ per pallet)</label>
    <input type="number" id="brandingCost" step="0.01" value="0.25">

    <label for="salePrice">Sale Price ($ per pallet)</label>
    <input type="number" id="salePrice" step="0.01" value="15.00">

    <button onclick="generatePallet()">Generate Pallet</button>
    <button onclick="downloadCutSheet()">Download Cut Sheet</button>

    <div id="output"></div>
    <div id="pallet-visual"></div>
  </div>

  <script>
    function parseValue(id) {
      const val = parseFloat(document.getElementById(id).value);
      return isNaN(val) ? 0 : val;
    }

    function generatePallet() {
      const length = parseValue('length');
      const width = parseValue('width');
      const boards = parseValue('boards');
      const bottomBoards = parseValue('bottomBoards');
      const boardWidth = parseValue('boardWidth');
      const thickness = parseValue('thickness');
      const stringers = parseValue('stringers');
      const stringerWidth = parseValue('stringerWidth');
      const stringerThickness = parseValue('stringerThickness');
      const stringerBdftCost = parseValue('stringerBdftCost');
      const notchCost = parseValue('notchCost');
      const priceBdft = parseValue('priceBdft');
      const nailsPerBoard = parseValue('nailsPerBoard');
      const nailCost = parseValue('nailCost');
      const laborCost = parseValue('laborCost');
      const treatmentCost = parseValue('treatmentCost');
      const brandingCost = parseValue('brandingCost');
      const salePrice = parseValue('salePrice');
      const species = document.getElementById('species').value;
      const notched = document.getElementById('notched').value === 'yes';

      const speciesWeight = {
        poplar: 2.5,
        oak: 3.6,
        gum: 3.2,
        pine: 2.8,
        hickory: 4.0
      };

      const boardVolume = (length * boardWidth * thickness) / 144;
      const totalBoardBdft = boardVolume * (boards + bottomBoards);
      const totalBoardWeight = totalBoardBdft * speciesWeight[species];
      const boardCost = totalBoardBdft * priceBdft;

      const totalStringerVolume = (length * stringerWidth * stringerThickness) / 144 * stringers;
      const totalStringerBdft = totalStringerVolume;
      const totalStringerWeight = totalStringerBdft * speciesWeight[species];
      const stringerCost = (totalStringerBdft * stringerBdftCost) + (notched ? (stringers * notchCost) : 0);

      const totalNails = nailsPerBoard * (boards + bottomBoards);
      const totalNailCost = totalNails * nailCost;

      const totalCost = boardCost + stringerCost + totalNailCost + laborCost + treatmentCost + brandingCost;
      const totalWeight = totalBoardWeight + totalStringerWeight;
      const margin = salePrice - totalCost;
      const marginPercent = (margin / salePrice) * 100;

      let output = `Pallet Dimensions: ${length}" x ${width}"\n`;
      output += `Top Deck Boards: ${boards}, Bottom Deck Boards: ${bottomBoards}\n`;
      output += `Deck Board Bdft: ${totalBoardBdft.toFixed(2)}\n`;
      output += `Deck Board Weight: ${totalBoardWeight.toFixed(2)} lbs\n`;
      output += `Stringer Bdft (Total): ${totalStringerBdft.toFixed(2)}\n`;
      output += `Stringer Weight: ${totalStringerWeight.toFixed(2)} lbs\n`;
      output += `Total Weight: ${totalWeight.toFixed(2)} lbs\n`;
      output += `Total Cost: $${totalCost.toFixed(2)}\n`;
      output += `Sale Price: $${salePrice.toFixed(2)}\n`;
      output += `Margin: $${margin.toFixed(2)} (${marginPercent.toFixed(1)}%)\n`;

      document.getElementById('output').innerText = output;

      // Visual Layout
      const visual = document.getElementById('pallet-visual');
      visual.innerHTML = '';
      const boardSpacing = 300 / (boards + 1);

      for (let i = 0; i < boards; i++) {
        const div = document.createElement('div');
        div.className = 'deck-board';
        div.style.width = '90%';
        div.style.left = '5%';
        div.style.top = `${(i + 1) * boardSpacing - 10}px`;
        div.innerText = `Top ${i + 1}`;
        visual.appendChild(div);
      }

      for (let i = 0; i < stringers; i++) {
        const div = document.createElement('div');
        div.className = 'stringer';
        div.style.height = '90%';
        div.style.top = '5%';
        div.style.left = `${(i + 1) * (300 / (stringers + 1)) - 10}px`;
        div.innerText = `Str ${i + 1}`;
        visual.appendChild(div);
      }

      for (let i = 0; i < bottomBoards; i++) {
        const div = document.createElement('div');
        div.className = 'bottom-board';
        div.style.width = '90%';
        div.style.left = '5%';
        div.style.bottom = `${(i + 1) * boardSpacing - 10}px`;
        div.innerText = `Bot ${i + 1}`;
        visual.appendChild(div);
      }
    }

    function downloadCutSheet() {
      const text = document.getElementById('output').innerText;
      const blob = new Blob([text], { type: 'text/plain' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = 'pallet_cut_sheet.txt';
      link.click();
    }
  </script>
</body>
</html>
