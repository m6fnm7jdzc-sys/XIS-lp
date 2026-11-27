<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- 試作確認用。一般公開時は公開方針に合わせて見直してください。 -->
  <meta name="robots" content="noindex, nofollow">

  <title>試作｜PRIVATE GYM XIS セミパーソナル</title>
  <meta
    name="description"
    content="PRIVATE GYM XISのセミパーソナルトレーニング。最大3名の少人数制で、相談しながら始めるトレーニング。"
  >

  <style>
    :root {
      --bg: #080e1c;
      --surface: #101a2d;
      --surface-light: #17243c;
      --text: #f5f7fb;
      --muted: #c5cfdf;
      --blue: #78b8ff;
      --gold: #e0bf7a;
      --border: #34435a;
      --notice: #ffe0a1;
      --max-width: 1040px;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN",
        "Hiragino Sans", "Yu Gothic", Meiryo, sans-serif;
      font-size: 16px;
      line-height: 1.8;
    }

    a {
      color: inherit;
    }

    a:focus-visible,
    summary:focus-visible {
      outline: 3px solid var(--gold);
      outline-offset: 4px;
    }

    .preview {
      padding: 9px 16px;
      background: #f8df9d;
      color: #241a06;
      text-align: center;
      font-size: 13px;
      font-weight: 700;
    }

    .container {
      width: min(100% - 40px, var(--max-width));
      margin: 0 auto;
    }

    .site-header {
      border-bottom: 1px solid var(--border);
      background: #080e1c;
    }

    .header-inner {
      min-height: 64px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .logo {
      margin: 0;
      color: #fff;
      font-size: 15px;
      font-weight: 800;
      letter-spacing: 0.12em;
      line-height: 1.3;
    }

    .logo span {
      color: var(--gold);
    }

    .header-note {
      color: var(--muted);
      font-size: 11px;
      text-align: right;
    }

    section {
      padding: 72px 0;
    }

    .section-alt {
      background: var(--surface);
    }

    .eyebrow {
      margin: 0 0 12px;
      color: var(--gold);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.16em;
      text-transform: uppercase;
    }

    h1,
    h2,
    h3,
    p {
      margin-top: 0;
    }

    h1 {
      margin-bottom: 22px;
      font-size: clamp(29px, 6vw, 54px);
      line-height: 1.45;
      letter-spacing: 0.02em;
    }

    h1 .accent {
      color: var(--gold);
    }

    h2 {
      margin-bottom: 20px;
      font-size: clamp(24px, 4.8vw, 36px);
      line-height: 1.5;
    }

    h3 {
      margin-bottom: 10px;
      font-size: 19px;
      line-height: 1.5;
    }

    p {
      margin-bottom: 16px;
    }

    .lead {
      color: var(--muted);
      font-size: 16px;
    }

    .hero {
      position: relative;
      overflow: hidden;
      padding: 76px 0 70px;
      background:
        radial-gradient(circle at 85% 18%, rgba(65, 130, 215, 0.22), transparent 35%),
        linear-gradient(145deg, #080e1c, #14213b);
    }

    .hero-inner {
      max-width: 780px;
    }

    .hero-sub {
      max-width: 660px;
      color: #e4ebf5;
      font-size: 17px;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 9px;
      margin: 26px 0;
    }

    .badge {
      padding: 7px 12px;
      border: 1px solid #51647e;
      border-radius: 999px;
      color: #fff;
      background: rgba(255, 255, 255, 0.04);
      font-size: 13px;
      font-weight: 700;
    }

    .button {
      display: inline-block;
      width: 100%;
      max-width: 360px;
      padding: 15px 20px;
      border-radius: 8px;
      background: var(--blue);
      color: #071426;
      text-align: center;
      text-decoration: none;
      font-weight: 800;
    }

    .button:hover {
      background: #a2ceff;
    }

    .button-note {
      margin: 10px 0 0;
      color: var(--muted);
      font-size: 13px;
    }

    .grid {
      display: grid;
      gap: 16px;
    }

    .card {
      padding: 24px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: var(--surface-light);
    }

    .card p:last-child {
      margin-bottom: 0;
    }

    .check-list {
      margin: 24px 0;
      padding: 0;
      list-style: none;
    }

    .check-list li {
      position: relative;
      margin: 10px 0;
      padding: 15px 16px 15px 43px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: rgba(255, 255, 255, 0.03);
    }

    .check-list li::before {
      position: absolute;
      left: 16px;
      color: var(--gold);
      content: "✓";
      font-weight: 800;
    }

    .diagram {
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 12px;
      margin: 28px 0;
      padding: 25px 16px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.03);
    }

    .diagram-box {
      min-width: 115px;
      padding: 12px 15px;
      border-radius: 8px;
      background: #213553;
      text-align: center;
      font-weight: 700;
    }

    .diagram-box strong {
      display: block;
      color: var(--gold);
      font-size: 23px;
      line-height: 1.3;
    }

    .diagram-arrow {
      color: var(--blue);
      font-size: 25px;
    }

    .small {
      color: var(--muted);
      font-size: 13px;
    }

    .number {
      margin-bottom: 8px;
      color: var(--gold);
      font-size: 26px;
      font-weight: 800;
    }

    .plan-name {
      margin-bottom: 5px;
      color: var(--gold);
      font-weight: 800;
    }

    .price {
      margin: 0;
      color: #fff;
      font-size: 34px;
      font-weight: 800;
      line-height: 1.4;
    }

    .price span {
      font-size: 15px;
      font-weight: 400;
    }

    .plan-note {
      margin: 8px 0 0;
      color: var(--muted);
      font-size: 14px;
    }

    .notice {
      padding: 16px;
      border-left: 3px solid var(--gold);
      background: rgba(224, 191, 122, 0.08);
      color: var(--notice);
      font-size: 14px;
    }

    .steps {
      display: grid;
      gap: 12px;
    }

    .step {
      padding: 18px 20px;
      border-left: 3px solid var(--blue);
      background: rgba(255, 255, 255, 0.04);
    }

    .step-label {
      margin-bottom: 4px;
      color: var(--gold);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.1em;
    }

    .step p:last-child {
      margin-bottom: 0;
    }

    details {
      margin-bottom: 10px;
      padding: 16px 18px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: rgba(255, 255, 255, 0.03);
    }

    summary {
      cursor: pointer;
      font-weight: 700;
    }

    details p {
      margin: 12px 0 0;
      color: var(--muted);
    }

    .info-table {
      width: 100%;
      border-collapse: collapse;
    }

    .info-table th,
    .info-table td {
      padding: 13px 8px;
      border-bottom: 1px solid var(--border);
      text-align: left;
      vertical-align: top;
    }

    .info-table th {
      width: 35%;
      color: var(--gold);
    }

    .contact-box {
      padding: 26px;
      border: 1px solid #526986;
      border-radius: 12px;
      background: var(--surface-light);
    }

    .disabled-button {
      display: inline-block;
      width: 100%;
      max-width: 360px;
      padding: 15px 20px;
      border: 0;
      border-radius: 8px;
      background: #526074;
      color: #fff;
      text-align: center;
      font: inherit;
      font-weight: 700;
      cursor: not-allowed;
    }

    footer {
      padding: 30px 20px 40px;
      border-top: 1px solid var(--border);
      color: var(--muted);
      text-align: center;
      font-size: 12px;
    }

    @media (min-width: 720px) {
      .grid-three {
        grid-template-columns: repeat(3, 1fr);
      }

      .hero {
        padding: 100px 0 90px;
      }

      section {
        padding: 90px 0;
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
    試作版｜料金の税区分・店舗情報・LINEの接続先などは未確定です
  </div>

  <header class="site-header">
    <div class="container header-inner">
      <p class="logo">PRIVATE GYM <span>XIS</span></p>
      <span class="header-note">SEMI PERSONAL<br>TRAINING</span>
    </div>
  </header>

  <main>
    <!-- 1. ファーストビュー -->
    <section class="hero">
      <div class="container hero-inner">
        <p class="eyebrow">PRIVATE GYM XIS</p>

        <h1>
          パーソナルを、<br>
          <span class="accent">料金で迷っていた方へ。</span>
        </h1>

        <p class="hero-sub">
          セミパーソナルという、もう一つの選択肢。<br>
          トレーナーに相談しながら、自分に合うペースで始められます。
        </p>

        <div class="badges" aria-label="サービスの特徴">
          <span class="badge">トレーナー1名につき最大3名</span>
          <span class="badge">1回40分</span>
          <span class="badge">月2回から</span>
        </div>

        <a class="button" href="#contact">LINE相談について</a>
        <p class="button-note">
          ※試作版のため、ボタンはページ内の案内へ移動します。
        </p>
      </div>
    </section>

    <!-- 2. 共感 -->
    <section class="section-alt">
      <div class="container">
        <p class="eyebrow">YOUR CONCERNS</p>
        <h2>こんな気持ち、ありませんか？</h2>

        <p class="lead">
          トレーナーに相談しながら運動を始めたい。<br>
          でも、料金や自分の体力が気になって、まだ一歩を踏み出せていない。
        </p>

        <ul class="check-list">
          <li>パーソナルトレーニングに興味はあるけれど、料金が気になる。</li>
          <li>一人でジムに行っても、何をすればよいか分からない。</li>
          <li>このフォームで合っているか、トレーナーに確認してほしい。</li>
          <li>運動が久しぶりで、自分にもできるか不安。</li>
          <li>生活に合うペースで運動を始めたい。</li>
        </ul>

        <p>
          そんな方に知ってほしいのが、XISのセミパーソナルトレーニングです。
          まずは、気になることを相談するところから始めてみませんか。
        </p>
      </div>
    </section>

    <!-- 3. セミパーソナルとは -->
    <section>
      <div class="container">
        <p class="eyebrow">WHAT IS SEMI PERSONAL?</p>
        <h2>マンツーマンではない。<br>でも、一人で悩まなくていい。</h2>

        <p class="lead">
          XISのセミパーソナルは、トレーナー1名が最大3名のお客様を
          サポートする少人数制のトレーニングです。
        </p>

        <div
          class="diagram"
          role="img"
          aria-label="トレーナー1名に対して、お客様は最大3名"
        >
          <div class="diagram-box">トレーナー<strong>1名</strong></div>
          <div class="diagram-arrow" aria-hidden="true">→</div>
          <div class="diagram-box">お客様<strong>最大3名</strong></div>
        </div>

        <p>
          体力や運動経験、目的を伺いながら、フォームや動きを確認します。
          トレーニングについて気になることは、トレーナーにご相談ください。
        </p>

        <p class="small">
          ※トレーナーが複数のお客様を担当するため、
          常に一人だけを担当するマンツーマン形式ではありません。
        </p>
      </div>
    </section>

    <!-- 4. 3つの強み -->
    <section class="section-alt">
      <div class="container">
        <p class="eyebrow">WHY XIS</p>
        <h2>XISの3つの特徴</h2>

        <div class="grid grid-three">
          <article class="card">
            <p class="number">01</p>
            <h3>最大3名の少人数制</h3>
            <p>
              トレーナー1名につき最大3名。
              それぞれのフォームや動きを確認しながらサポートします。
            </p>
          </article>

          <article class="card">
            <p class="number">02</p>
            <h3>経験に合わせて始める</h3>
            <p>
              体力や運動経験、目的を伺いながら、
              できる範囲からトレーニングを進めます。
            </p>
          </article>

          <article class="card">
            <p class="number">03</p>
            <h3>選べる3つの回数</h3>
            <p>
              月2回・月4回・月8回から、
              生活に合う通い方を考えられます。
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- 5. 初心者への案内 -->
    <section>
      <div class="container">
        <p class="eyebrow">FOR BEGINNERS</p>
        <h2>「私にもできるかな？」<br>から始めて大丈夫。</h2>

        <p>
          運動が初めての方も、久しぶりの方も、
          最初から上手にできる必要はありません。
        </p>

        <p>
          体力や運動経験、気になっていることを伺いながら、
          できるところから進めます。
          不安なことがあれば、遠慮なくお話しください。
        </p>

        <p class="small">
          ※痛みや持病など、運動について気になることがある方は事前にご相談ください。
          必要に応じて、かかりつけの医師にもご確認ください。
        </p>

        <a class="button" href="#contact">相談方法を見る</a>
      </div>
    </section>

    <!-- 6. 料金 -->
    <section class="section-alt">
      <div class="container">
        <p class="eyebrow">PRICE</p>
        <h2>生活に合わせて選べる、<br>3つの料金プラン。</h2>

        <p class="lead">
          どのプランが自分に合うか、相談しながら考えていただけます。
        </p>

        <p class="notice">
          【税込・税別：要確認】<br>
          【入会金・その他費用：要確認】<br>
          公開前に、料金の税区分と必要な費用をご確認ください。
        </p>

        <div class="grid grid-three">
          <article class="card">
            <p class="plan-name">月2回プラン</p>
            <p class="price">9,800<span>円／月</span></p>
            <p class="plan-note">1回あたり 4,900円</p>
          </article>

          <article class="card">
            <p class="plan-name">月4回プラン</p>
            <p class="price">17,600<span>円／月</span></p>
            <p class="plan-note">1回あたり 4,400円</p>
          </article>

          <article class="card">
            <p class="plan-name">月8回プラン</p>
            <p class="price">32,000<span>円／月</span></p>
            <p class="plan-note">1回あたり 4,000円</p>
          </article>
        </div>

        <p class="small" style="margin-top: 18px;">
          ※各プランの1回あたりの金額は、月の回数をすべて利用した場合に、
          月額を回数で割った金額です。1回40分です。<br>
          ※予約・キャンセル・振替・休会・退会の条件：【要確認】
        </p>

        <a class="button" href="#contact">料金について相談する</a>
      </div>
    </section>

    <!-- 7. 無料体験：受付開始前の表示 -->
    <section>
      <div class="container">
        <p class="eyebrow">TRIAL</p>
        <h2>まずは、体験してから<br>考えていただけます。</h2>

        <p>
          XISでは、セミパーソナルトレーニングの無料体験を予定しています。
          トレーニング体験やフォーム確認、サービス・料金の説明を想定しています。
        </p>

        <p>
          体験したからといって、入会する必要はありません。
          ご自身に合うかどうかを、ご検討ください。
        </p>

        <p class="notice">
          無料体験は準備中です。<br>
          【受付開始日・予約枠・予約方法：要確認】
        </p>

        <p class="small">
          2026年12月の先行実施、2027年1月の本格開始を想定しています。
          開始日は、人員と予約枠が確定してから決定します。
        </p>

        <a class="button" href="#contact">LINE相談について</a>
      </div>
    </section>

    <!-- 8. 体験から入会まで -->
    <section class="section-alt">
      <div class="container">
        <p class="eyebrow">FLOW</p>
        <h2>相談・体験から、<br>入会までの流れ。</h2>

        <div class="steps">
          <div class="step">
            <p class="step-label">STEP 01</p>
            <h3>まずは相談</h3>
            <p>
              料金やトレーニングについて、気になることをご相談ください。
              LINEの接続先は【要確認】です。
            </p>
          </div>

          <div class="step">
            <p class="step-label">STEP 02</p>
            <h3>無料体験</h3>
            <p>
              トレーニング体験やフォーム確認を予定しています。
              受付開始日と予約方法は【要確認】です。
            </p>
          </div>

          <div class="step">
            <p class="step-label">STEP 03</p>
            <h3>サービス・料金の説明</h3>
            <p>
              通い方や料金について説明を受け、
              気になることをご確認いただけます。
            </p>
          </div>

          <div class="step">
            <p class="step-label">STEP 04</p>
            <h3>ご自身で検討</h3>
            <p>
              体験後、入会するかどうかをご自身でお考えください。
              入会手続きと開始時期は【要確認】です。
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- 9. よくある質問 -->
    <section>
      <div class="container">
        <p class="eyebrow">FAQ</p>
        <h2>よくある質問</h2>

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
            フォームや動きについて、気になることはご相談ください。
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
            【税込・税別：要確認】です。
            【入会金・その他費用：要確認】です。
          </p>
        </details>

        <details>
          <summary>予約の変更・キャンセルや振替はできますか？</summary>
          <p>
            【予約・変更・キャンセル・振替の条件：要確認】です。
          </p>
        </details>

        <details>
          <summary>休会・退会はできますか？</summary>
          <p>【休会・退会の条件：要確認】です。</p>
        </details>

        <details>
          <summary>体験時の持ち物は何ですか？</summary>
          <p>【服装・持ち物・体験の所要時間：要確認】です。</p>
        </details>

        <details>
          <summary>Web予約はできますか？</summary>
          <p>【Web予約の有無：要確認】です。</p>
        </details>
      </div>
    </section>

    <!-- 10. 店舗情報 -->
    <section class="section-alt">
      <div class="container">
        <p class="eyebrow">ACCESS</p>
        <h2>店舗情報</h2>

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
              <th scope="row">営業時間</th>
              <td>【要確認】</td>
            </tr>
            <tr>
              <th scope="row">アクセス</th>
              <td>【最寄り駅・徒歩時間：要確認】</td>
            </tr>
            <tr>
              <th scope="row">駐車場</th>
              <td>【要確認】</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- 11. 相談案内 -->
    <section id="contact">
      <div class="container">
        <p class="eyebrow">CONTACT</p>
        <h2>始め方に迷っているなら、<br>まずは相談から。</h2>

        <p>
          パーソナルに興味はあるけれど、料金が気になる。
          一人で始めるのも少し不安。
        </p>

        <p>
          そんな方に、XISのセミパーソナルという選択肢を。
          気になることがあれば、公式LINEからご相談いただけるよう準備します。
        </p>

        <div class="contact-box">
          <h3>公式LINEでの相談</h3>
          <p>
            料金やトレーニング、体験についてのご質問を受け付ける想定です。
          </p>

          <!-- 公式LINEのURL確定後、このボタンをリンクに差し替えます。 -->
          <button class="disabled-button" type="button" disabled>
            LINEのURLは未設定です
          </button>

          <p class="small" style="margin: 12px 0 0;">
            ※試作版では、LINEへの接続・体験予約はできません。
          </p>
        </div>
      </div>
    </section>
  </main>

  <footer>
    PRIVATE GYM XIS<br>
    このページは内容確認用の試作版です。
  </footer>
</body>
</html>
