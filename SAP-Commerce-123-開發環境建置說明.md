1. 安裝 [Docker Desktop](https://www.docker.com/products/docker-desktop/) 軟體

2. 先在 Visual Studio Code 安裝 [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) 擴充套件

3. 取得 `hybris123` 專案原始碼並下載 [`HYBRISCOMM6600P_6-70003031.ZIP`](https://drive.google.com/file/d/1AwOseBuY7KkNw1yC5BxaiwZz9WAHBAUK/view?usp=sharing) (`1.91GB`) 壓縮檔放到專案根目錄

    ```sh
    git clone https://github.com/doggy8088/hybris123.git
    ```

4. 使用 Visual Studio Code 開啟 `hybris123` 資料夾到容器中

    開啟資料夾後點擊右下角提示的 `Reopen in Container` 按鈕

    ![image](https://user-images.githubusercontent.com/88981/192712814-5e5d49e4-6c48-4142-9521-db4b6edfc4cc.png)

    等待 20 分鐘左右讓整個開發環境設定完畢

    > 參考文件: [SAP Commerce 123](https://help.sap.com/docs/SAP_COMMERCE/3fb5dcdfe37f40edbac7098ed40442c0/a1ef894ac89545e79c470c726b487d13.html?version=6.6.0.0)

5. 開啟 Terminal 並啟動 SAP Commerce 123 網站

    ```sh
    sdk use java 11.0.16.1-tem

    cd $HYBRIS_HOME_DIR/hybris123
    mvn clean package -DskipTests

    java -jar target/hybris123.war
    ```

    > 本機開啟 <http://localhost:8080/> 網頁

6. 開啟 Terminal 並啟動 hybris 伺服器

    ```sh
    sdk use java 8.0.345-tem

    # 先進入 $HYBRIS_HOME_DIR/installer 資料夾
    cd $HYBRIS_HOME_DIR/installer

    # Sets up system but leaves it uninitialized (約 20 秒完成)
    ./install.sh -r b2b_acc setup

    # Initializes system (可能需要 10 分鐘才能初始化完畢)
    ./install.sh -r b2b_acc initialize

    # Starts the hybris server (以下命令會跑在前景，可能需要 5 分鐘才能啟動伺服器)
    ./install.sh -r b2b_acc start
    ```
