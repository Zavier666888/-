
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>晚餐点餐菜单</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f5f5f0;color:#222;font-family:Arial,sans-serif}
main{max-width:680px;margin:auto;padding:22px 15px}
h1{text-align:center}
.panel{background:white;padding:18px;border-radius:16px;margin:15px 0}
.tabs{display:flex;flex-wrap:wrap;gap:8px}
button{cursor:pointer;border-radius:10px;padding:11px;border:1px solid #ddd;background:white}
.tab.active,.submit{background:#315b48;color:white}
.items{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:15px}
.item.selected{background:#e4eee7;border-color:#315b48}
input,textarea{width:100%;padding:12px;border:1px solid #ddd;border-radius:10px;font-size:16px}
textarea{min-height:80px}
.submit{width:100%;border:0;margin-top:12px}
.remove{color:#a33;border:0}
</style>
</head>
<body>
<main>
<h1>今晚吃什么？</h1>

<section class="panel">
<h3>选择菜品</h3>
<div class="tabs" id="tabs"></div>
<div class="items" id="items"></div>
</section>

<section class="panel">
<h3>自定义菜品</h3>
<input id="custom" placeholder="输入想吃的菜名">
<button onclick="addCustom()">添加菜品</button>
</section>

<section class="panel">
<h3>我的订单</h3>
<div id="orders">还没有选择菜品</div>
<button onclick="clearOrders()">清空订单</button>
</section>

<section class="panel">
<h3>备注（选填）</h3>
<textarea id="note" placeholder="填写备注，例如：少辣"></textarea>
<button class="submit" onclick="submitOrder()">提交订单</button>
<p id="status"></p>
</section>
</main>

<script>
const EMAIL="wangzy20100611@gmail.com";

const menu={
"米饭":["普通蒸米饭","蛋炒饭"],
"面":["汤面","方便面","炒面","火鸡面"],
"肉类":["辣椒炒肉","孜然牛肉","黑椒牛肉"],
"海鲜类":["油焖大虾","椒盐虾"],
"蔬菜类":["有什么吃什么"]
};

let category="米饭";
let selected=[];

function render(){
  document.getElementById("tabs").innerHTML=
    Object.keys(menu).map(c=>
      `<button class="tab ${c===category?"active":""}"
      onclick="category='${c}';render()">${c}</button>`
    ).join("");

  document.getElementById("items").innerHTML=
    menu[category].map(n=>
      `<button class="item ${selected.includes(n)?"selected":""}"
      onclick="toggle('${n}')">${n}</button>`
    ).join("");

  document.getElementById("orders").innerHTML=
    selected.length
    ?selected.map((n,i)=>
      `<p>${n} <button class="remove"
      onclick="removeItem(${i})">删除</button></p>`
    ).join("")
    :"还没有选择菜品";
}

function toggle(n){
  selected=selected.includes(n)
    ?selected.filter(x=>x!==n)
    :[...selected,n];
  render();
}

function removeItem(i){
  selected.splice(i,1);
  render();
}

function addCustom(){
  const input=document.getElementById("custom");
  const n=input.value.trim();
  if(!n)return;
  if(!selected.includes(n))selected.push(n);
  input.value="";
  render();
}

function clearOrders(){
  selected=[];
  render();
}

async function submitOrder(){
  const status=document.getElementById("status");
  if(!selected.length){
    status.textContent="请先选择菜品";
    return;
  }

  const body=[
    "晚餐订单",
    ...selected.map((n,i)=>(i+1)+". "+n),
    "备注："+(document.getElementById("note").value||"无")
  ].join("\n");

  try{
    const response=await fetch(
      "https://formsubmit.co/ajax/"+encodeURIComponent(EMAIL),
      {
        method:"POST",
        headers:{"Accept":"application/json"},
        body:new URLSearchParams({
          "_subject":"收到新的晚餐订单",
          "订单内容":body
        })
      }
    );

    const result=await response.json();
    status.textContent=response.ok&&result.success
      ?"订单提交成功！"
      :"提交失败，请检查邮箱验证和网络。";
  }catch(e){
    status.textContent="网络连接失败，请稍后重试。";
  }
}

render();
</script>
</body>
</html>
