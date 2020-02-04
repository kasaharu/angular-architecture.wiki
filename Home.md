1. アーキテクチャ
    - T.B.D
2. TypeScript のコンパイルオプション
    - noUnusedLocals : 未使用変数の検出をするため
    - strictNullChecks : 予期しない null の混入を防ぐため
    - noImplicitAny : 暗黙の any として扱われないように


### memo
- applications layer (とくに usecase) は「契約による設計」を意識して「事前条件 / 事後条件 / 不変条件」を考えたほうがよさそう

### やりたいこと
- HTTP の cache
- testing factory
    - mock data の簡略化
    - HTTP test の簡略化