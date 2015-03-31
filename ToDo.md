## 最終的な目標
* ここに目標を書く

## 中間的な目標
* 自分がよく使うタグの組み合わせを取得しよう！(Association Rule Mining)

## 些細な修正
### 全体の構造について
* **Aanalystクラスの再命名**  
Aanalyst はtypo  
Analystはふつう「人」なのでAnalyzerなどのほうがよいかもしれない  
Analyzerは何をどう分析するのかが漠然としすぎている  

### Aanalystクラスについて
* **メンバの再命名**  
@tag_count_listはlistではないので，@tag_frequencyなどが妥当か？  
@tag_count_listをハンドルするためのクラスTagInformationなどを作って内部にHashを保持させ，tag_frequency_by_nameなどのメソッドを用意することも検討  

* **ランダム抽出部分に.sample()を使おう**  
そのまま  

### Recommenderクラスについて
* **メソッドの再命名？**
get_article(tag)は何もgetしてない．  
articles_with_tag(tag)とかか？