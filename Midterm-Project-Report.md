### 一、動機
    
這是從老師的範例中所找到的題目，而這個題目之所以會吸引我的主要原因為現在許多人在開車時常常會遇到棘手的停車問題，這可能是因為開車技巧的不熟練或是停車格不易停車的等等因素，因此若能設計出一套自動停車系統，可以分析停車格位置且能自動的將車子導入停車格，如此一來將有效解決這個令人困擾的停車問題。

### 二、功能

利用三軸加速器手動控制車子，使其停在已經畫好的停車格裡，而整個停車的模擬過程則顯示於網頁上。其中三軸加速器的傾斜方向控制車子的前進、後退、左轉以及右轉，而傾斜的角度則控制車子的速度，角度越大則速度越快。接著可以將剛才的停車路徑記錄下來，這時只要按下replay的按鈕，網頁畫面就會自動地依照這個停車路徑重新跑一次停車的整個過程。

### 三、程式碼

這次的期中project主要是由*kl25_sensors_midterm.c*與*sensors-RGraph_midterm1*這兩個code所完成的，code的完整檔案已上傳至Github上了。以下就code內容作簡單介紹:	

  ***kl25_sensors_midterm.c***

這部分的程式碼我主要是沿用lab5所提供的範例，包括如何讀取三軸加速器的加速度資料，然後再將這些資料傳進來。

  ***sensors-RGraph_midterm1***

這部分的程式碼我主要是沿用lab5所提供的範例，包括如何從kl25_sensors_midterm.c讀取三軸加速器的加速度和位移資料，然後再依據自己所要設計的功能做延伸。

首先我使用了以下的code來繪製停車場與停車場內的停車格，並顯示停車格的位置:
    
    <body>
    <p> parking location(blue):</p>
    <p> x-position 170.00~230.00</p>
    <p> y-position 170.00~220.00</p>
    <div id ="container">
    <canvas id="myCanvas" width="400" height="400" style="border:5px solid #d3d3d3;"></canvas>
    <div id ="parking_location"></div>
    <div id ="car"></div>
    </div>
    </body>

接著我使用了以下的code來根據所讀取到的位移資料，繪製模擬車子的停車路徑，並顯示目前車子的位置與停車狀況(當停入停車格時顯示Well，否則顯示Not)。

    <body>
    <p> car(red):</p>
    <p id="demo"></p>
    <p id="demo1"></p>
    <p id="demo2"></p>
    </body>
    <script>
    document.getElementById("demo").innerHTML ="x-position " +posx+ "~" +(50+posx)+ "\n";
    document.getElementById("demo1").innerHTML ="y-position " +posy+ "~" +(40+posy)+ "\n";
    if((posx>170&&posx<180)&&(posy>170&&posy<180)) {
       document.getElementById("demo2").innerHTML ="parking condition:Well";
    }
    else {
       document.getElementById("demo2").innerHTML ="parking condition:Not";
    } 
    elem = document.getElementById("car");
    elem.style.top = posx + 'px'; 
    elem.style.left = posy + 'px';
    </script>
    
最後則是設計一個功能可以將剛才的停車路徑記錄下來，此時只要按下replay的按鈕，網頁畫面就會自動地依照這個停車路徑重新跑一次停車的整個過程，並顯示replay狀況(當replay完成時顯示Finish，否則顯示Not)。我使用了以下的code來達成此目的:

    <body>
    <p><br><br>
    Click the button to replay the parking way
    <button onclick="myMove()">Replay</button>
    </p>
    <p> car(red):</p>
    <p id="demo3"></p>
    <p id="demo4"></p>
    <p id="demo5"></p>
    </body>
    
    <script>
    var re_elem = document.getElementById("re_car");
    re_elem.style.top = re_posx + 'px'; 
    re_elem.style.left = re_posy + 'px';
    document.getElementById("demo3").innerHTML ="x-position " +re_posx+ "~" +(50+re_posx)+ "\n";
    document.getElementById("demo4").innerHTML ="y-position " +re_posy+ "~" +(40+re_posy)+ "\n";
    if(replay_condition==1){
       document.getElementById("demo5").innerHTML ="replay condition:Finish";
    }
    else{
       document.getElementById("demo5").innerHTML ="replay condition:Not";
    }

    function myMove() {   
      var a = 0;
      var re_elem ;
      var id = setInterval(frame, 20);
      function frame() {
        if(re_posx==posx){
           clearInterval(id);
           replay_condition=1;
        }
        else{
          a++;   
          re_posx=d4[a];
          re_posy=d5[a];
          replay_condition=0;
        } 
      }
    }
    </script>

### 四、	遇到的問題

在整個設計的過程中，我遇到的困難包括:

1. 網頁的模擬畫面會一直lag，欲解決這個問題我調整了讀寫xdata的頻率，如此一來就可以大幅改善網頁會一直lag的問題了。

### 五、	心得與結論

這是我第一次寫javascript，因此在寫的過程難免會遇到不知如何下手的情況，還好網路上有許多的資源可以參考和學習，包括如何顯示動態畫面以及控制按鈕的設定等等，這對我在完成這次的期中project很有幫助。只是因為這是初學，所以在寫的時候也比較沒有考慮到code的完整性與執行的效率。也因此我希望能夠對這一方面多多琢磨，在未來如果還有機會參與相關的設計，就可以大幅改善這些問題了。