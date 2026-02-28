<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini CRM - Client Lead Management</title>

<style>
body{
    margin:0;
    font-family: Arial, Helvetica, sans-serif;
    background:#f4f6f9;
}

/* Sidebar */
.sidebar{
    width:220px;
    height:100vh;
    background:#1e293b;
    color:white;
    position:fixed;
    padding:20px;
}

.sidebar h2{
    text-align:center;
    margin-bottom:30px;
}

.sidebar a{
    display:block;
    color:white;
    text-decoration:none;
    padding:10px;
    margin:5px 0;
    border-radius:5px;
}

.sidebar a:hover{
    background:#334155;
}

/* Main Content */
.main{
    margin-left:240px;
    padding:20px;
}

.header{
    display:flex;
    justify-content:space-between;
    align-items:center;
}

button{
    padding:8px 15px;
    border:none;
    background:#2563eb;
    color:white;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#1d4ed8;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:20px;
    background:white;
}

th, td{
    padding:12px;
    text-align:left;
    border-bottom:1px solid #ddd;
}

th{
    background:#2563eb;
    color:white;
}

.status{
    padding:5px 10px;
    border-radius:5px;
    font-size:12px;
}

.new{ background:#facc15; }
.contacted{ background:#38bdf8; }
.converted{ background:#22c55e; color:white; }

/* Modal */
.modal{
    display:none;
    position:fixed;
    top:0;left:0;
    width:100%;
    height:100%;
    background:rgba(0,0,0,0.5);
    justify-content:center;
    align-items:center;
}

.modal-content{
    background:white;
    padding:20px;
    width:300px;
    border-radius:8px;
}

.modal input{
    width:100%;
    padding:8px;
    margin:5px 0;
}
</style>
</head>

<body>

<div class="sidebar">
    <h2>Mini CRM</h2>
    <a href="#">Dashboard</a>
    <a href="#">Leads</a>
</div>

<div class="main">

<div class="header">
    <h1>Client Leads</h1>
    <button onclick="openModal()">+ Add Lead</button>
</div>

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Source</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody id="leadTable">
    </tbody>
</table>
</div>

<!-- Modal -->
<div class="modal" id="leadModal">
<div class="modal-content">
    <h3>Add Lead</h3>
    <input type="text" id="name" placeholder="Name">
    <input type="email" id="email" placeholder="Email">
    <input type="text" id="source" placeholder="Source">
    <button onclick="addLead()">Save</button>
</div>
</div>

<script>
let leads = [];

function openModal(){
    document.getElementById("leadModal").style.display="flex";
}

function closeModal(){
    document.getElementById("leadModal").style.display="none";
}

function addLead(){
    const name = document.getElementById("name").value;
    const email = document.getElementById("email").value;
    const source = document.getElementById("source").value;

    const lead = {
        name,
        email,
        source,
        status:"new"
    };

    leads.push(lead);
    closeModal();
    renderLeads();
}

function renderLeads(){
    const table = document.getElementById("leadTable");
    table.innerHTML="";

    leads.forEach((lead,index)=>{
        table.innerHTML += `
        <tr>
        <td>${lead.name}</td>
        <td>${lead.email}</td>
        <td>${lead.source}</td>
        <td>
            <select onchange="updateStatus(${index},this.value)">
                <option value="new">New</option>
                <option value="contacted">Contacted</option>
                <option value="converted">Converted</option>
            </select>
            <span class="status ${lead.status}">${lead.status}</span>
        </td>
        </tr>
        `;
    });
}

function updateStatus(index,value){
    leads[index].status = value;
    renderLeads();
}

window.onclick = function(event){
    const modal = document.getElementById("leadModal");
    if(event.target==modal){
        modal.style.display="none";
    }
}
</script>

</body>
</html>
