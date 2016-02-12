









 
public partial class Form1 : Form
    {
        static Random rand = new Random();
        /** データの種類*/
        enum TYPE
        {
            SHIKAKU,     // 四角形
            SANKAKU     // 三角形
        };
        /** 種類。処理を分けるのに利用する*/
        List<TYPE> type = new List<TYPE>();
        /** 底辺*/
        List<float> teihen = new List<float>();
        /** 高さ*/
        List<float> takasa = new List<float>();

        /** 初期化*/
        public Form1()
        {
            InitializeComponent();

            // 初期化
            for (int i = 0; i < 5; i++)
            {
                // 四角形の作成
                instantiateShikaku();
                // 三角形の作成
                instantiateSankaku();
            }
        }

        /** 四角形を作成*/
        void instantiateShikaku()
        {
            // 種類を四角形にする
            type.Add(TYPE.SHIKAKU);
            // 底辺に1～10の乱数を求める
            teihen.Add(rand.Next(1, 11));
            // 高さに1～99の乱数を求める
            takasa.Add(rand.Next(1, 11));
        }

        /** 三角形を作成*/
        void instantiateSankaku()
        {
            // 種類を三角形にする
            type.Add(TYPE.SANKAKU);
            // 底辺に1～10の乱数を求める
            teihen.Add(rand.Next(1, 11));
            // 高さに1～10の乱数を求める
            takasa.Add(rand.Next(1, 11));