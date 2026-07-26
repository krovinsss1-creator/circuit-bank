<template>
  <section class="cashback section">
    <!-- Blur circle -->
    <div class="cashback__blur-circle"></div>

    <!-- Background frame with gradient and blur -->
    <div class="cashback__bg-frame">
      <!-- Decorative large "C" letters -->
      <div class="cashback__deco-c cashback__deco-c--1">С</div>
      <div class="cashback__deco-c cashback__deco-c--2">С</div>
    </div>

    <!-- Glass overlay with gradient -->
    <div class="cashback__glass">
      <!-- Decorative bar on top-right -->
      <div class="cashback__deco-bar"></div>

      <div class="cashback__content">
        <div class="cashback__text-block">
          <div class="cashback__text-wrapper">
            <h2 class="cashback__title">Get up to 70% сashback with our card.</h2>
          </div>

          <div class="cashback__info">
            <p class="cashback__subtitle">In more then 28 markets and shops</p>

            <div class="cashback__partners">
              <div class="partner-card partner-card--card">
                <img src="/images/card.svg" alt="Card" class="partner-card__img" />
              </div>
              <div class="partner-card">
                <img src="/images/amazon.svg" alt="Amazon" class="partner-card__img partner-card__img--contain" />
              </div>
              <div class="partner-card">
                <img src="/images/nike.svg" alt="Nike" class="partner-card__img partner-card__img--nike" />
              </div>
              <div class="partner-card">
                <img src="/images/partner.svg" alt="Partner" class="partner-card__img partner-card__img--contain" />
              </div>
            </div>
          </div>
        </div>

        <button class="btn btn--white">Apply for a card</button>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
.cashback {
  background: $gradient-cashback;
  backdrop-filter: $blur-backdrop;
  -webkit-backdrop-filter: $blur-backdrop;

  &__blur-circle {
    position: absolute;
    width: 530px;
    height: 520.14px;
    border-radius: 50%;
    background: #39C5A3;
    filter: blur(183.4px);
    top: -48px;
    left: -45px;
    pointer-events: none;
  }

  &__bg-frame {
    position: absolute;
    top: 80px;
    left: 120px;
    width: 864px;
    height: 205px;
    pointer-events: none;
  }

  &__deco-c {
    position: absolute;
    font-weight: $fw-bold;
    font-size: 1616.31px;
    line-height: 0.8;
    color: transparent;
    pointer-events: none;
    user-select: none;

    &--1 {
      background: linear-gradient(-79deg, rgba(105,161,150,0.21) 0%, rgba(208,228,234,0.21) 30%, rgba(41,142,171,0.21) 73%);
      -webkit-background-clip: text;
      background-clip: text;
      top: -1046.04px;
      left: -1034.75px;
    }

    &--2 {
      background: linear-gradient(15deg, rgba(255,255,255,0.21) 3%, rgba(81,119,158,0.21) 79%);
      -webkit-background-clip: text;
      background-clip: text;
      top: -1046px;
      left: 51px;
    }
  }

  &__glass {
    position: absolute;
    inset: 0;
    background: linear-gradient(123deg, rgba(255,201,115,0.4) 0%, rgba(17,138,178,0.4) 20%);
    backdrop-filter: blur(100px);
    -webkit-backdrop-filter: blur(100px);
    box-shadow: 0 4px 4px rgba(0,0,0,0.25);
    display: flex;
    align-items: center;
    justify-content: center;
  }

  &__deco-bar {
    position: absolute;
    top: 642px;
    left: 658px;
    width: 101.86px;
    height: 98.75px;
  }

  &__content {
    position: relative;
    z-index: 10;
    display: flex;
    flex-direction: column;
    gap: 60px;
    width: 100%;
    max-width: 1320px;
    padding: 0 120px;
  }

  &__text-block {
    display: flex;
    flex-direction: column;
    gap: 72px;
  }

  &__text-wrapper {
    max-width: 881px;
  }

  &__title {
    font-size: $fs-72;
    font-weight: $fw-semibold;
    line-height: 1;
    color: $color-white;
  }

  &__info {
    display: flex;
    flex-direction: column;
    gap: 40px;
    max-width: 580px;
  }

  &__subtitle {
    font-size: $fs-36;
    font-weight: $fw-medium;
    line-height: 0.8;
    color: $color-white;
  }

  &__partners {
    display: flex;
    align-items: center;
    gap: 20px;
  }
}

.partner-card {
  width: 342px;
  height: 342px;
  border-radius: 102.6px;
  background: linear-gradient(174deg, rgba(255,255,255,0.2) 35%, rgba(105,180,199,0.2) 100%);
  backdrop-filter: blur(40px);
  -webkit-backdrop-filter: blur(40px);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;

  &--card {
    .partner-card__img {
      width: 228px;
      height: 259.92px;
      object-fit: cover;
    }
  }

  &__img {
    width: 100%;
    height: 100%;
    object-fit: cover;

    &--contain {
      width: 181.26px;
      height: 181.26px;
      object-fit: contain;
    }

    &--nike {
      width: 389.12px;
      height: 218.88px;
      object-fit: cover;
      margin-left: -23.94px;
      margin-top: 61.56px;
    }
  }
}
</style>
