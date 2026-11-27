<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- 試作版。noindexは非公開にする機能ではありません。 -->
  <meta name="robots" content="noindex, nofollow">

  <title>試作｜PRIVATE GYM XIS セミパーソナル</title>

  <meta
    name="description"
    content="PRIVATE GYM XISのセミパーソナルトレーニング。トレーナー1名につき最大3名の少人数制です。"
  >

  <style>
    :root {
      --black: #080d16;
      --navy: #101c2e;
      --navy-light: #1b2d46;
      --blue: #86c5f3;
      --gold: #d8bd84;
      --white: #ffffff;
      --light: #f1f3f5;
      --text: #17202e;
      --muted: #526071;
      --border: #d9dfe5;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      padding-bottom: calc(88px + env(safe-area-inset-bottom));
      background: var(--white);
      color: var(--text);
      font-family:
        -apple-system,
        BlinkMacSystemFont,
        "Hiragino Kaku Gothic ProN",
        "Hiragino Sans",
        "Yu Gothic",
        Meiryo,
        sans-serif;
      font-size: 16px;
      line-height: 1.8;
    }

    h1,
    h2,
    h3,
    p {
      margin-top: 0;
    }

    a {
      color: inherit;
    }

    a:focus-visible,
    summary:focus-visible,
    button:focus-visible {
      outline: 3px solid #e4b552;
      outline-offset: 4px;
    }

    .wrap {
      width: min(100% - 36px, 760px);
      margin: 0 auto;
    }

    .preview {
      padding: 9px 14px;
      background: #f7e6b7;
      color: #352b12;
      text-align: center;
      font-size: 12px;
      font-weight: 700;
    }

    /* ヘッダー */

    .header {
      background: var(--white);
      color: var(--navy);
      border-bottom: 1px solid #e5e9ed;
    }

    .header-inner {
      min-height: 66px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .logo {
      margin: 0;
      font-size: 15px;
      font-weight: 900;
      letter-spacing: 0.1em;
      line-height: 1.3;
    }

    .logo span {
      color: #96713a;
    }

    .header-info {
      margin: 0;
      text-align: right;
      font-size: 11px;
      font-weight: 700;
      line-height: 1.5;
    }

    /* ファーストビュー */

    .hero {
      overflow: hidden;
      background:
        radial-gradient(
          circle at 85% 20%,
          rgba(93, 160, 220, 0.25),
          transparent 38%
        ),
        linear-gradient(145deg, #070c15, #172841);
      color: var(--white);
    }

    .hero-inner {
      padding: 48px 0 0;
    }

    .hero-label {
      margin-bottom: 12px;
      color: var(--gold);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.14em;
    }

    .hero h1 {
      margin-bottom: 16px;
      font-size: clamp(29px, 7vw, 48px);
      line-height: 1.45;
      letter-spacing: 0.02em;
    }

    .hero h1 span {
      color: var(--gold);
    }

    .hero-sub {
      color: #e3ebf5;
      font-size: 15px;
    }

    .hero-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin: 22px 0;
    }

    .hero-tags span {
      padding: 6px 11px;
      border: 1px solid #687d98;
      border-radius: 999px;
      color: var(--white);
      font-size: 12px;
      font-weight: 700;
    }

    .hero-photo {
      min-height: 190px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-top: 28px;
      padding: 24px;
      border: 1px dashed #71849c;
      border-bottom: 0;
      background: rgba(255, 255, 255, 0.04);
      color: #d0ddeb;
      text-align: center;
      font-size: 13px;
    }

    /* 共通 */

    section {
      padding: 64px 0;
    }

    .light-section {
      background: var(--light);
    }

    .dark-section {
      background: var(--navy);
      color: var(--white);
    }

    .section-label {
      margin-bottom: 8px;
      color: #98743c;
      text-align: center;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.15em;
    }

    .dark-section .section-label {
      color: var(--gold);
    }

    .section-title {
      margin-bottom: 22px;
      text-align: center;
      font-size: clamp(24px, 5.5vw, 34px);
      line-height: 1.5;
    }

    .section-lead {
      color: var(--muted);
    }

    .dark-section .section-lead {
      color: #d2dce8;
    }

    .small {
      color: var(--muted);
      font-size: 13px;
    }

    .dark-section .small {
      color: #d0dbe9;
    }

    .button {
      display: block;
      width: 100%;
      max-width: 390px;
      margin: 0 auto;
      padding: 15px 18px;
      border: 0;
      border-radius: 999px;
      background: var(--blue);
      color: #071625;
      text-align: center;
      text-decoration: none;
      font: inherit;
      font-size: 15px;
      font-weight: 900;
      line-height: 1.5;
    }

    .button:hover {
      background: #a8d9fa;
    }

    .button-disabled {
      background: #68798a;
      color: #ffffff;
      cursor: not-allowed;
    }

    .button-note {
      margin: 9px 0 0;
      text-align: center;
      font-size: 12px;
    }

    /* 体験案内 */

    .offer-section {
      padding: 30px 0 42px;
      background: var(--white);
    }

    .offer {
      overflow: hidden;
      border: 2px solid var(--gold);
      border-radius: 9px;
      text-align: center;
    }

    .offer-head {
      padding: 11px 14px;
      background: var(--navy);
      color: var(--white);
      font-weight: 800;
    }

    .offer-body {
      padding: 23px 16px;
    }

    .offer-main {
      margin-bottom: 8px;
      color: var(--navy);
      font-size: 25px;
      font-weight: 900;
      line-height: 1.5;
    }

    .offer-body p:last-child {
      margin-bottom: 0;
    }

    /* お悩み */

    .concern-title {
      padding: 17px;
      background: var(--navy);
      color: var(--white);
      text-align: center;
      font-size: 18px;
      font-weight: 800;
    }

    .concern-list {
      margin: 0;
      padding: 6px 22px;
      list-style: none;
      background: var(--white);
      box-shadow: 0 8px 24px rgba(16, 28, 46, 0.08);
    }

    .concern-list li {
      position: relative;
      padding: 17px 0 17px 30px;
      border-bottom: 1px dashed #cbd3dc;
      font-size: 15px;
      font-weight: 700;
    }

    .concern-list li:last-child {
      border-bottom: 0;
    }

    .concern-list li::before {
      position: absolute;
      left: 0;
      color: #3476a8;
      content: "✓";
      font-size: 20px;
      font-weight: 900;
    }

    .bridge {
      padding: 42px 0;
      background: #111b2a;
      color: var(--white);
      text-align: center;
    }

    .bridge p {
      margin-bottom: 6px;
    }

    .bridge strong {
      color: var(--gold);
      font-size: 23px;
    }

    /* セミパーソナルの説明 */

    .diagram {
      display: flex;
      justify-content: center;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin: 25px 0;
      padding: 24px 12px;
      border: 1px solid #d9e2eb;
      border-radius: 10px;
      background: #f5f8fb;
    }

    .diagram-box {
      min-width: 115px;
      padding: 12px;
      border-radius: 8px;
      background: var(--navy);
      color: var(--white);
      text-align: center;
      font-size: 13px;
      font-weight: 700;
    }

    .diagram-box strong {
      display: block;
      color: var(--gold);
      font-size: 24px;
      line-height: 1.4;
    }

    .diagram-arrow {
      color: #337ba9;
      font-size: 24px;
    }

    /* 特徴カード */

    .feature-list {
      display: grid;
      gap: 24px;
      margin-top: 30px;
    }

    .feature-card {
      overflow: hidden;
      border-radius: 12px;
      background: var(--white);
      box-shadow: 0 8px 24px rgba(16, 28, 46, 0.08);
    }

    .photo-placeholder {
      min-height: 180px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      background: linear-gradient(135deg, #263c57, #152235);
      color: #d8e4ef;
      text-align: center;
      font-size: 13px;
    }

    .feature-body {
      padding: 24px;
    }

    .point {
      margin-bottom: 8px;
      color: #98743c;
      font-size: 13px;
      font-weight: 900;
      letter-spacing: 0.12em;
    }

    .feature-body h3 {
      margin-bottom: 10px;
      font-size: 20px;
      line-height: 1.5;
    }

    .feature-body p:last-child {
      margin-bottom: 0;
      font-size: 14px;
    }

    /* トレーニング・流れ */

    .training-box {
      padding: 24px;
      border: 1px solid #53677e;
      border-radius: 10px;
      background: var(--navy-light);
    }

    .training-box strong {
      color: var(--gold);
      font-size: 22px;
    }

    .training-box p:last-child {
      margin-bottom: 0;
    }

    .mid-cta {
      padding: 42px 0;
      background: var(--white);
      text-align: center;
    }

    .mid-cta h2 {
      margin-bottom: 18px;
      font-size: 22px;
    }

    .flow-list {
      display: grid;
      gap: 14px;
      margin-top: 26px;
    }

    .flow-item {
      padding: 20px;
      border: 1px solid var(--border);
      border-radius: 9px;
      background: var(--white);
    }

    .flow-number {
      margin-bottom: 5px;
      color: #98743c;
      font-size: 12px;
      font-weight: 900;
      letter-spacing: 0.1em;
    }

    .flow-item h3 {
      margin-bottom: 7px;
      font-size: 18px;
    }

    .flow-item p:last-child {
      margin-bottom: 0;
      font-size: 14px;
    }

    /* 料金 */

    .notice {
      padding: 15px;
      border-left: 3px solid #aa854d;
      background: #fff8e8;
      color: #604b25;
      font-size: 13px;
    }

    .price-grid {
      display: grid;
      gap: 14px;
      margin-top: 24px;
    }

    .price-card {
      overflow: hidden;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--white);
      text-align: center;
    }

    .price-head {
      padding: 11px;
      background: var(--navy);
      color: var(--white);
      font-weight: 800;
    }

    .price-body {
      padding: 22px 14px;
    }

    .price {
      margin: 0;
      color: var(--navy);
      font-size: 34px;
      font-weight: 900;
      line-height: 1.4;
    }

    .price span {
      font-size: 14px;
      font-weight: 500;
    }

    .price-per {
      margin: 8px 0 0;
      color: var(--muted);
      font-size: 14px;
    }

    /* トレーナー・アクセス */

    .trainer-card {
      padding: 24px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--white);
      text-align: center;
    }

    .trainer-photo {
      width: 135px;
      height: 135px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 18px;
      border: 1px dashed #96713a;
      border-radius: 50%;
      color: var(--muted);
      font-size: 12px;
    }

    .map-placeholder {
      min-height: 150px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 20px;
      border: 1px dashed #a8b3bf;
      background: #e8edf1;
      color: var(--muted);
      text-align: center;
      font-size: 13px;
    }

    .info-table {
      width: 100%;
      border-collapse: collapse;
      background: var(--white);
      font-size: 14px;
    }

    .info-table th,
    .info-table td {
      padding: 13px 10px;
      border-bottom: 1px solid #e2e7ec;
      text-align: left;
      vertical-align: top;
    }

    .info-table th {
      width: 35%;
      background: #eaf0f5;
    }

    /* Q&A */

    details {
      margin-bottom: 11px;
      padding: 16px 18px;
      border-radius: 8px;
      background: var(--white);
      color: var(--text);
    }

    summary {
      cursor: pointer;
      font-weight: 800;
    }

    details p {
      margin: 12px 0 0;
      color: var(--muted);
      font-size: 14px;
    }

    /* 最後の案内 */

    .final {
      background: linear-gradient(145deg, #101c2e, #263c57);
      color: var(--white);
      text-align: center;
      scroll-margin-top: 20px;
    }

    .final p {
      color: #e0e9f3;
    }

    .final .small {
      color: #d0dbe9;
    }

    footer {
      padding: 28px 18px 35px;
      background: var(--black);
      color: #c3cfdb;
      text-align: center;
      font-size: 12px;
    }

    /* 画面下の固定ボタン */

    .fixed-cta {
      position: fixed;
      right: 0;
      bottom: 0;
      left: 0;
      z-index: 100;
      padding: 8px 14px calc(8px + env(safe-area-inset-bottom));
      border-top: 1px solid #42546a;
      background: rgba(8, 13, 22, 0.96);
      text-align: center;
    }

    .fixed-cta p {
      margin: 0 0 5px;
      color: #e2e9f1;
      font-size: 11px;
    }

    .fixed-cta .button {
      padding: 10px 16px;
    }

    @media (min-width: 720px) {
      .hero-inner {
        padding-top: 70px;
      }

      .feature-card {
        display: grid;
        grid-template-columns: 1fr 1fr;
      }

      .feature-card:nth-child(even) .photo-placeholder {
        order: 2;
      }

      .price-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
    }
  </style>
</head>

<body>

  <div class="preview">
    試作版｜料金の税区分・店舗情報・LINEなどは要確認です
  </div>

  <!-- ヘッダー -->
  <header class="header">
    <div class="wrap header-inner">
      <p class="logo">PRIVATE GYM <span>XIS</span></p>
      <p class="header-info">
        セミパーソナル<br>
        【アクセス：要確認】
      </p>
    </div>
  </header>

  <main>

    <!-- 1. ファーストビュー -->
    <section class="hero">
      <div class="wrap hero-inner">

        <p class="hero-label">PRIVATE GYM XIS</p>

        <h1>
          パーソナルを、<br>
          <span>料金で迷っていた方へ。</span>
        </h1>

        <p class="hero-sub">
          セミパーソナルという、もう一つの選択肢。<br>
          トレーナーに相談しながら、<br>
          自分に合うペースで始められます。
        </p>

        <div class="hero-tags">
          <span>最大3名の少人数制</span>
          <span>1回40分</span>
          <span>月2回から選べる</span>
        </div>

        <a class="button" href="#contact">
          相談・体験の案内を見る
        </a>

        <p class="button-note">
          ※無料体験は準備中です。
        </p>

        <div class="hero-photo">
          【ここにXISの店舗・トレーニング写真を配置予定】
        </div>

      </div>
    </section>

    <!-- 2. 無料体験の案内 -->
    <section class="offer-section">
      <div class="wrap">

        <div class="offer">
          <div class="offer-head">はじめての方へ</div>

          <div class="offer-body">
            <p class="offer-main">無料体験を予定しています</p>

            <p>
              体験してから、自分に合うか考えられます。<br>
              体験したからといって、入会する必要はありません。
            </p>

            <p class="small">
              【受付開始日・予約枠・予約方法：要確認】
            </p>
          </div>
        </div>

      </div>
    </section>

    <!-- 3. お悩み -->
    <section class="light-section">
      <div class="wrap">

        <p class="section-label">YOUR CONCERNS</p>
        <h2 class="section-title">
          こんな気持ち、<br>
          ありませんか？
        </h2>

        <div class="concern-title">
          トレーニングに興味はあるけれど…
        </div>

        <ul class="concern-list">
          <li>パーソナルに通いたいけれど、料金が気になる。</li>
          <li>一人でジムに行っても、何をすればいいか分からない。</li>
          <li>フォームが合っているか、トレーナーに確認してほしい。</li>
          <li>運動が久しぶりで、自分にもできるか不安。</li>
          <li>生活に合うペースで運動を始めたい。</li>
        </ul>

      </div>
    </section>

    <!-- 4. つなぎ -->
    <div class="bridge">
      <div class="wrap">
        <p>そんな方に知ってほしい</p>
        <strong>セミパーソナルという選択肢。</strong>
      </div>
    </div>

    <!-- 5. セミパーソナルとは -->
    <section>
      <div class="wrap">

        <p class="section-label">WHAT IS SEMI PERSONAL?</p>

        <h2 class="section-title">
          マンツーマンではない。<br>
          でも、一人で悩まなくていい。
        </h2>

        <p class="section-lead">
          XISのセミパーソナルは、トレーナー1名が最大3名のお客様を
          サポートする少人数制のトレーニングです。
        </p>

        <div
          class="diagram"
          role="img"
          aria-label="トレーナー1名に対して、お客様は最大3名"
        >
          <div class="diagram-box">
            トレーナー
            <strong>1名</strong>
          </div>

          <div class="diagram-arrow" aria-hidden="true">→</div>

          <div class="diagram-box">
            お客様
            <strong>最大3名</strong>
          </div>
        </div>

        <p>
          体力や運動経験、目的を伺いながら、
          フォームや動きを確認します。
          気になることは、トレーナーにご相談ください。
        </p>

        <p class="small">
          ※トレーナーが複数のお客様を担当するため、
          常に一人だけを担当するマンツーマン形式ではありません。
        </p>

      </div>
    </section>

    <!-- 6. XISの特徴 -->
    <section class="light-section">
      <div class="wrap">

        <p class="section-label">WHY XIS</p>
        <h2 class="section-title">XISの3つの特徴</h2>

        <div class="feature-list">

          <article class="feature-card">
            <div class="photo-placeholder">
              【フォームを確認している写真を配置予定】
            </div>

            <div class="feature-body">
              <p class="point">POINT 01</p>
              <h3>最大3名の少人数制</h3>
              <p>
                トレーナー1名につき最大3名。
                それぞれのフォームや動きを確認しながら、
                トレーニングをサポートします。
              </p>
            </div>
          </article>

          <article class="feature-card">
            <div class="photo-placeholder">
              【トレーナーが話を聞いている写真を配置予定】
            </div>

            <div class="feature-body">
              <p class="point">POINT 02</p>
              <h3>体力や運動経験に合わせて始める</h3>
              <p>
                運動が久しぶりの方も、まずは今の体力や
                気になっていることをお聞かせください。
                できる範囲から進めます。
              </p>
            </div>
          </article>

          <article class="feature-card">
            <div class="photo-placeholder">
              【XISでのトレーニング写真を配置予定】
            </div>

            <div class="feature-body">
              <p class="point">POINT 03</p>
              <h3>生活に合わせて選べる回数</h3>
              <p>
                月2回・月4回・月8回の3つのプランから、
                ご自身の生活に合うペースを考えられます。
              </p>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- 7. トレーニング案内 -->
    <section class="dark-section">
      <div class="wrap">

        <p class="section-label">TRAINING</p>

        <h2 class="section-title">
          「私にもできるかな？」<br>
          から始めて大丈夫。
        </h2>

        <p class="section-lead">
          運動が初めての方も、久しぶりの方も、
          最初から上手にできる必要はありません。
        </p>

        <div class="training-box">
          <p><strong>1回40分のセミパーソナル</strong></p>

          <p>
            ご自身の体力や運動経験に合わせて身体を動かします。
            フォームや動きについて、気になることはご相談ください。
          </p>

          <p class="small">
            ※具体的なトレーニング内容・使用する設備：【要確認】
          </p>

          <p class="small">
            ※痛みや持病など、運動について気になることがある方は
            事前にご相談ください。必要に応じて、
            かかりつけの医師にもご確認ください。
          </p>
        </div>

      </div>
    </section>

    <!-- 中間の相談導線 -->
    <div class="mid-cta">
      <div class="wrap">
        <h2>
          まずは気になることを、<br>
          相談するところから。
        </h2>

        <a class="button" href="#contact">
          相談・体験の案内を見る
        </a>
      </div>
    </div>

    <!-- 8. 料金 -->
    <section class="light-section">
      <div class="wrap">

        <p class="section-label">PRICE</p>
        <h2 class="section-title">料金プラン</h2>

        <p class="section-lead" style="text-align: center;">
          生活に合う回数を、3つのプランから選べます。
        </p>

        <p class="notice">
          【税込・税別：要確認】<br>
          【入会金・その他の費用：要確認】<br>
          公開前に、税区分と必要な費用をご確認ください。
        </p>

        <div class="price-grid">

          <article class="price-card">
            <div class="price-head">月2回プラン</div>
            <div class="price-body">
              <p class="price">9,800<span>円／月</span></p>
              <p class="price-per">1回あたり 4,900円</p>
            </div>
          </article>

          <article class="price-card">
            <div class="price-head">月4回プラン</div>
            <div class="price-body">
              <p class="price">17,600<span>円／月</span></p>
              <p class="price-per">1回あたり 4,400円</p>
            </div>
          </article>

          <article class="price-card">
            <div class="price-head">月8回プラン</div>
            <div class="price-body">
              <p class="price">32,000<span>円／月</span></p>
              <p class="price-per">1回あたり 4,000円</p>
            </div>
          </article>

        </div>

        <p class="small" style="margin-top: 18px;">
          ※1回あたりの金額は、月の回数をすべて利用した場合に、
          月額を回数で割った金額です。1回40分です。<br>
          ※予約・キャンセル・振替・休会・退会の条件：【要確認】
        </p>

      </div>
    </section>

    <!-- 9. 体験までの流れ -->
    <section>
      <div class="wrap">

        <p class="section-label">TRIAL FLOW</p>

        <h2 class="section-title">
          相談・体験から<br>
          ご検討までの流れ
        </h2>

        <p class="section-lead" style="text-align: center;">
          無料体験は準備中です。<br>
          受付開始日・予約枠・予約方法は【要確認】です。
        </p>

        <div class="flow-list">

          <div class="flow-item">
            <p class="flow-number">STEP 01</p>
            <h3>まずは相談</h3>
            <p>
              トレーニングや料金について、気になることをご相談ください。
              LINEの接続先は【要確認】です。
            </p>
          </div>

          <div class="flow-item">
            <p class="flow-number">STEP 02</p>
            <h3>無料体験</h3>
            <p>
              トレーニング体験やフォーム確認を予定しています。
              体験の詳細は確定後にご案内します。
            </p>
          </div>

          <div class="flow-item">
            <p class="flow-number">STEP 03</p>
            <h3>サービス・料金の説明</h3>
            <p>
              通い方や料金についてご説明する予定です。
              気になることをご確認ください。
            </p>
          </div>

          <div class="flow-item">
            <p class="flow-number">STEP 04</p>
            <h3>ご自身で検討</h3>
            <p>
              体験後、入会するかどうかをご自身でお考えください。
              体験したからといって、入会する必要はありません。
            </p>
          </div>

        </div>
      </div>
    </section>

    <!-- 10. トレーナー紹介 -->
    <section class="light-section">
      <div class="wrap">

        <p class="section-label">TRAINER</p>
        <h2 class="section-title">トレーナー紹介</h2>

        <div class="trainer-card">
          <div class="trainer-photo">
            写真<br>【要素材】
          </div>

          <h3>【トレーナー名：要確認】</h3>

          <p class="small">
            【保有資格・指導経験・紹介文：要確認】
          </p>
        </div>

      </div>
    </section>

    <!-- 11. アクセス -->
    <section>
      <div class="wrap">

        <p class="section-label">ACCESS</p>
        <h2 class="section-title">店舗情報・アクセス</h2>

        <div class="map-placeholder">
          【地図・店舗外観を配置予定】
        </div>

        <table class="info-table">
          <tbody>
            <tr>
              <th scope="row">店舗名</th>
              <td>PRIVATE GYM XIS</td>
            </tr>

            <tr>
              <th scope="row">住所</th>
              <td>【要確認】</td>
            </tr>

            <tr>
              <th scope="row">アクセス</th>
              <td>【最寄り駅・徒歩時間：要確認】</td>
            </tr>

            <tr>
              <th scope="row">営業時間</th>
              <td>【要確認】</td>
            </tr>

            <tr>
              <th scope="row">駐車場</th>
              <td>【要確認】</td>
            </tr>
          </tbody>
        </table>

      </div>
    </section>

    <!-- 12. よくある質問 -->
    <section class="dark-section">
      <div class="wrap">

        <p class="section-label">Q&amp;A</p>
        <h2 class="section-title">よくある質問</h2>

        <details>
          <summary>運動が久しぶりでも参加できますか？</summary>
          <p>
            はい。体力や運動経験、目的を伺いながら、
            できる範囲から進めます。不安なことは事前にご相談ください。
          </p>
        </details>

        <details>
          <summary>セミパーソナルは何人で行いますか？</summary>
          <p>
            トレーナー1名につき、お客様は最大3名です。
            具体的な進め方は【要確認】です。
          </p>
        </details>

        <details>
          <summary>マンツーマンのように、ずっと見てもらえますか？</summary>
          <p>
            トレーナーが複数のお客様をサポートする形式のため、
            常に一人だけを担当するマンツーマンとは異なります。
            フォームや動きについてはご相談ください。
          </p>
        </details>

        <details>
          <summary>体験したら、入会しなければなりませんか？</summary>
          <p>
            いいえ。体験したからといって、入会する必要はありません。
            ご自身に合うかどうかをご検討ください。
          </p>
        </details>

        <details>
          <summary>無料体験はいつから予約できますか？</summary>
          <p>
            【受付開始日・予約枠・予約方法：要確認】です。
            確定後にご案内します。
          </p>
        </details>

        <details>
          <summary>料金は税込ですか？ 入会金はありますか？</summary>
          <p>
            【税込・税別：要確認】です。<br>
            【入会金・その他費用：要確認】です。
          </p>
        </details>

        <details>
          <summary>予約の変更・キャンセルや振替はできますか？</summary>
          <p>
            【予約・キャンセル・振替の条件：要確認】です。
          </p>
        </details>

        <details>
          <summary>体験時の持ち物は何ですか？</summary>
          <p>
            【服装・持ち物・体験の所要時間：要確認】です。
          </p>
        </details>

        <details>
          <summary>Web予約はできますか？</summary>
          <p>【Web予約の有無：要確認】です。</p>
        </details>

      </div>
    </section>

    <!-- 13. 最後の相談案内 -->
    <section class="final" id="contact">
      <div class="wrap">

        <p class="section-label">CONTACT</p>

        <h2 class="section-title">
          始め方に迷っているなら、<br>
          まずは相談から。
        </h2>

        <p>
          パーソナルに興味はあるけれど、料金が気になる。<br>
          一人で始めるのも少し不安。
        </p>

        <p>
          そんな方に、XISのセミパーソナルという選択肢を。<br>
          気になることを相談できる窓口を準備します。
        </p>

        <!-- LINE URL確定後、このボタンをリンクに差し替えます。 -->
        <button class="button button-disabled" type="button" disabled>
          LINEのURLは未設定です
        </button>

        <p class="small" style="margin-top: 12px;">
          ※試作版では、LINEへの接続・体験予約はできません。<br>
          ※無料体験は準備中です。
        </p>

      </div>
    </section>

  </main>

  <footer>
    PRIVATE GYM XIS<br>
    このページは内容確認用の試作版です。
  </footer>

  <!-- 画面下の固定ボタン -->
  <div class="fixed-cta">
    <p>無料体験を予定しています〈準備中〉</p>
    <a class="button" href="#contact">相談・体験の案内を見る</a>
  </div>

</body>
</html>
