## Benchmark Results of Ollama LLM Models. 

### Notes 01/28/2026

- Prompts Used 
```
  "この日本の住所の緯度経度座標を教えてください: 東京都墨田区押上１丁目１−２"
  "次の座標について、住所を「都道府県・市区町村レベル」に要約してください: 35.7107543838,139.6200434882"
  "この住所[杉並区成田東２−３−１]とこの住所[杉並区本天沼３−２−１]間のルートを取得し、距離を 教えてください。" 
  "東京タワーから六本木駅まで、何メートル歩かなければならないのか。"
  "日比谷公園周辺の観光スポットはどこですか？"
  "この住所 [東京都文京区本駒込2-28-8]の半径500m圏内のPOIを取得してください。POIをカテゴリ別にリストアップしてください。"
  "住所[沖縄 県那覇市松山2-10-13]から半径2000m圏内の人口統計データを用いて、小さなレトロなコ ーヒーショップの理想的な立地かどうかご提案ください。"
```

- LLMs Used
  - okamototk/gemma3-tools:12b
  - qwen3:4b
  - qwen3:8b   
  - ministral-3:8b-instruct-2512-q8_0
  - ministral-3:3b-instruct-2512-q8_0
  - llama3.1:8b
                          
- General Problems Encountered 
  - Very verbose Japanese Tool Description confuses the LLMs. 
  - MapFan Tools return non-standard JSON Format which some models have difficulties parsing.
  - MapFan Tools return very verbose JSON data which slows down the LLM. 
  - MapFan Tool `mapfan_calc_route` parameters are confusing. The source and destination points are String 
and Models like Llama gets confused if the string should be (Longitude,Latitude) or (Latitude,Longitude).
  - For CSV data like the 500m Mesh Census Data, Japanese column names are not understandable to all LLMs tested.  
 
- Problems Encountered with Specific LLMs
  - Gemma-Tools
    * mixes Languages (Thai?) in output response
    * dumps output data as Json
    * incomplete output
    * can not handle complex JSON structures. 
    * no reasoning
  - Llama
    * repeats calling the tool (mapfan_calc_route) on error without even changing parameters. 
    * can not handle complex JSON structures. 
    * no reasoning
  - Ministral
    * 3B mixes Language (Russian?) in output response
    * can not handle complex JSON structures. 
    * no reasoning
  - Qwen
    * 4B always outputs its Thinking notes, making the output very verbose.
    * can not handle complex JSON structures. 

- Personal Notes
  - Qwen and Ministral  have very organized output
  - Qwen:8b seems to have reasoning capability 
 