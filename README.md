# ImageProcessingLab

画像処理アルゴリズムの画質、計算量、実行時間を比較する独立した研究リポジトリ。まず [ImageAlgebraLab](experiments/ImageAlgebraLab/README.md) と [画像評価ルール](docs/technical/IMAGE_EFFECT_RND_EVALUATION_RULES.md) を参照する。

## 移行元と実行環境

2026-12-28 に ArtifactStudio の `1be48be86ddcdc5eb45e99c06932c883cc0fda73` から研究ディレクトリを同じ相対パスで移行した。移行前の履歴は ArtifactStudio に残る。過去の記録にある ArtifactStudio 直下の `experiments/` は本リポジトリ直下に読み替える。

各 Lab の手順と依存パッケージを確認する。製品ソースのハッシュ取得や製品テスト素材を使う実験では、次のパスに対応する ArtifactStudio のチェックアウトが必要になる。製品ファイルはこの Git リポジトリに含めない。

| ローカル参照先 | 用途 |
| --- | --- |
| `Artifact/` | エフェクト実装との比較 |
| `ArtifactCore/` | 色変換などの実装照合 |
| `tests/ArtifactCore/` | 契約テストと入力素材 |

Windows で隣に ArtifactStudio がある場合は、必要に応じてリポジトリ直下から以下で参照を設定できる。ジャンクション内の編集は製品側に直接反映されるため、読み取りに限定する。

```powershell
foreach ($name in 'Artifact','ArtifactCore','tests') {
    $target = Resolve-Path -LiteralPath "../ArtifactStudio/$name" -ErrorAction Stop
    if (-not (Test-Path -LiteralPath $name)) {
        New-Item -ItemType Junction -Path $name -Target $target.Path
    }
}
```

## 研究とレビュー手順

- [AtmosphericGlowBlurRD](experiments/AtmosphericGlowBlurRD/README.md)
- [blur-rd](experiments/blur-rd)
- [CinematicLooksLab](experiments/CinematicLooksLab/README.md)
- [ColorMatchLab](experiments/ColorMatchLab/README.md)
- [CreativeEffectsLab](experiments/CreativeEffectsLab/EVALUATION_PLAN.md)
- [DenoiseLab](experiments/DenoiseLab/README.md)
- [DepthDisplacementLab](experiments/DepthDisplacementLab/EVALUATION_PLAN.md)
- [DepthMapLab](experiments/DepthMapLab/README.md)
- [DepthOfFieldLab](experiments/DepthOfFieldLab/README.md)
- [DetailSharpeningLab](experiments/DetailSharpeningLab/README.md)
- [FilmEffectsLab](experiments/FilmEffectsLab/README.md)
- [GlowLab](experiments/GlowLab/README.md)
- [ImageAlgebraLab](experiments/ImageAlgebraLab/README.md)
- [ImageCorrectionSuite](experiments/ImageCorrectionSuite/README.md)
- [InpaintLab](experiments/InpaintLab/README.md)
- [MaterialSeparationLab](experiments/MaterialSeparationLab/README.md)
- [MatteLab](experiments/MatteLab/README.md)
- [ObjectRemovalLab](experiments/ObjectRemovalLab/README.md)
- [OutlineLab](experiments/OutlineLab/README.md)
- [ParallaxLab](experiments/ParallaxLab/README.md)
- [PencilPrintLab](experiments/PencilPrintLab/README.md)
- [PrecisionLab](experiments/PrecisionLab/README.md)
- [RetargetLab](experiments/RetargetLab/README.md)
- [RetroImageLab](experiments/RetroImageLab/README.md)
- [review_harness](experiments/review_harness/README.md)
- [SeamlessTextureLab](experiments/SeamlessTextureLab/README.md)
- [UpscaleLab](experiments/UpscaleLab/README.md)
- [VectorTraceLab](experiments/VectorTraceLab/README.md)
- [WatercolorLab](experiments/WatercolorLab/README.md)
