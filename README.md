## 如何建立自己的web server

利用的語言是python

為甚麼是python而不是javascript，因為javascript受限於security無法存取本地端的硬碟。

- 使用ai寫的程式碼，依樣的敘述，出現不一樣的server.py，裡面用的套件(程式碼)不一樣
  最後必須在指定用甚麼套件，才產生一樣的程式碼

- 使用ai寫程式的心得：太棒了超級快速雖然跟我平時用的chatgpt不太依樣，因為她只給結果不給過程和對話超級方便。

  1. 我的命力令是` 利用python 和flask 寫一個server`
  1. python server.py

  出現錯誤訊息 modulenotfounderror : no module named 'flask'
  解決方法:pip install flask

  安裝的時候，vscode 建議我不要安裝全局的套件所以我現在要來建立一個虛擬環境
  終端機裡面敲入
  ```
  python -m venv .venv # 其中.venv是使用者指定的端套件安裝根目錄
  ```

  1. 執行python:create enviroment 指令，依照畫面指示選擇venv

  # 建立一個簡單的 Flask server
# filepath: /workspaces/teacher1007/server.py

from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, Flask!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)

     