### 一、動機
    
這個題目基本上是在網路上所看到的，因為消費者在購物的時候，常常會因為不清楚自己所想要買的商品到底放置在賣場的何處而感到困擾，因此為了解決這個擾人的問題，決定親手做做看這個主題。

### 二、功能

在剛開始的時候，顧客可以選擇一個商品，如此一來，車子便會引導顧客走到商品的放置處，然後在到達所選商品的放置處時，車子便會發出蜂鳴聲，藉此來提醒顧客已經到達目的地。而當顧客購買完所需商品之後，車子便會引導顧客走至結帳處，並在到達時發出蜂鳴聲。而在整個行動的過程中，車子會自動繞過障礙物(像是牆壁、行人)，並且可以正確地到達目的地。

### 三、實作過程

這次的期中project主要是由XBee_test.c與XBee_Servos.c這兩個code所完成的，code的完整檔案已上傳至Github上。

**XBee_test.c**

這部分的程式碼我主要是沿用lab11所提供的範例，包括如何將輸入的command藉由XBee傳至車子，以及回傳車子所接收到的訊號等等。除此之外，我在這裡面加了一些詢問顧客所想要購物的商品，或是是否要結帳的一些指令，如此一來，車子便可以根據顧客所輸入的command，引導顧客前往相對應的位置。

    printf("a.buy something \n");
    if (command != 'a'){
        printf("b.pay the bill \n");
        printf("c.finishing \n");
    }   
    if (command == 'a') {
        printf("1.water \n");
        printf("2.produce 2 \n");
    }
    printf("Enter command ('q' to exit): ");
    command = getchar();
    clean_buffer();
    if (command == 'q') {
        printf ("Bye!\n");
        break;
    }
    printf("Your choice:");                
    switch (command){
        case 'a':
           printf("buy something \n");
           break;
        case '1':
           printf("buy water \n");
           break;
        case '2':
           printf("buy product 2\n");
           break;
        case 'b':
           printf("go to pay the billq\n");
           break;
        case 'c':
           printf("shopping finishing\n");
           break;
        default:
           printf("Invalid Command\n");
	   break;         
    }

**XBee_Servos.c**

這部分的程式碼我主要是沿用lab11所提供的範例，包括如何藉由XBee接收來自於板子端所輸入的command，以及根據所收到的命令指令，讓車子做出相對應的行動等等。除此之外，我在這裡面也加了可以讓車子走到特定位置的功能，藉此模擬購物車引導顧客走到商品放置處的情況。我的初步想法主要是將商品與車子所在的位置座標化，藉此車子就能根據兩者間的相對應位置，以先走y座標，再走x座標的方式走到目的地。然而此想法只適用於賣場中並沒有任何的障礙物，這與實際情況不符。因此我設計了一個功能使得行進中的車子可以繞過障礙物(Ex:牆壁、其他人員)，且還能在這之後精準的到達目的地。這個功能主要是靠類似於以下的程式碼來完成:

    if (ping_cm(18)<10){
        drive_speeds(-50, 50);
	pause(900);
        drive_speeds(0, 0);
        drive_speeds(100, 100);
        pause(1000);
        drive_speeds(0, 0);
        if (y_move>0){
           x_move=x_move+5;
        }
        else {
           x_move=x_move-5;
        }              
        drive_speeds(0, 0);
        drive_speeds(50, -50);
        pause(900);
        drive_speeds(0, 0);
    }   

### 四、	遇到的問題與可能的改善方式

在整個設計的過程中，我遇到的困難包括:

1. 車子在移動的過程中，可能會因為外在的因素(Ex:地板的材質)而有所偏差，因此若能用webcam對商品位置進行判斷以及在移動位置上進行修正的話，將可以有效提升車子引導的精確性。

### 五、 心得與結論

這次的Final Project應該是我第一次花這麼多的時間嘗試設計出如何讓車子可以根據使用者所下的命令，做出相對應的行動的功能，因此在寫的過程難免會遇到不知如何下手的情況，還好在網路上有許多的資源可以參考和學習，包括如何讓車子走到特定位置等等，這對我在完成這次的期中project很有幫助。而這次Final Project原本是有要用webcam做商品辨識(藉由一維條碼或QR code)的，只是因為我對於opencv以及Qt的運用還並不是很熟悉，所以到了最後並沒有做出來，這實在是蠻可惜的。也因此我希望能夠對這一方面多多琢磨，在未來如果還有機會參與相關的設計，就可以做出比較完善的功能了。