<template>
  <section class="security section">
    <!-- Blur circle -->
    <div class="security__blur-circle"></div>

    <!-- Background frame -->
    <div class="security__bg-frame">
      <!-- Decorative "C" -->
      <div class="security__deco-c">С</div>

      <!-- Decorative bar -->
      <div class="security__deco-bar"></div>

      <!-- Decorative bar right -->
      <div class="security__deco-bar-right"></div>

      <!-- Security illustration SVG -->
      <div class="security__illustration"></div>
    </div>

    <!-- Glass overlay -->
    <div class="security__glass">
      <div class="security__content">
        <div class="security__text-block">
          <h2 class="security__title">Your Security Is Our Top Priority. Bank with Confidence.</h2>

          <div class="security__features">
            <div class="security__feature">
              <h3 class="security__feature-title">24/7 Fraud Monitoring</h3>
              <p class="security__feature-desc">
                Our advanced systems analyze every transaction in real-time.<br />
                If we detect unusual activity—like a purchase in a location<br />
                you don't normally visit — we may contact you immediately<br />
                to verify it.
              </p>
            </div>

            <div class="security__feature">
              <h3 class="security__feature-title">Advanced Encryption</h3>
              <p class="security__feature-desc">
                We use industry-leading encryption (like 128-bit SSL) to create a secure connection between your device and our bank, ensuring that your data remains private and inaccessible to others.
              </p>
            </div>
          </div>
        </div>

        <button class="btn btn--dark">Learn more</button>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
.security {
  background: $gradient-security;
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
    background: linear-gradient(-55deg, rgba(255,255,255,0.21) 26%, rgba(38,144,171,0.21) 91%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    top: -456px;
    left: 427px;
    user-select: none;
  }

  &__deco-bar {
    position: absolute;
    top: 642px;
    left: 658px;
    width: 101.86px;
    height: 98.75px;
  }

  &__deco-bar-right {
    position: absolute;
    top: 340px;
    right: 0;
    width: 344px;
    height: 356px;
    background: linear-gradient(0deg, rgba(53,147,167,1) 5%, rgba(67,147,158,1) 87%);
    filter: blur(57.87px);
  }

  &__illustration {
    position: absolute;
    top: 80px;
    left: 120px;
    width: 1200px;
    height: 680px;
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
  }

  &__content {
    position: relative;
    z-index: 10;
    display: flex;
    flex-direction: column;
    gap: 60px;
    max-width: 1018px;
    padding: 80px 120px;
  }

  &__text-block {
    display: flex;
    flex-direction: column;
    gap: 60px;
  }

  &__title {
    font-size: $fs-72;
    font-weight: $fw-semibold;
    line-height: 1;
    color: $color-white;
  }

  &__features {
    display: flex;
    flex-direction: column;
    gap: 60px;
    max-width: 625px;
  }

  &__feature {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  &__feature-title {
    font-size: $fs-36;
    font-weight: $fw-semibold;
    line-height: 1;
    color: $color-white;
  }

  &__feature-desc {
    font-size: $fs-20;
    font-weight: $fw-regular;
    line-height: 1;
    color: $color-white;
  }
}

.btn--dark {
  width: 150px;
  height: 40px;
  border-radius: 1000px;
  background: $color-black;
  color: $color-white;
  border: 1px solid $color-black;
  font-family: $font-family;
  font-size: $fs-14;
  font-weight: $fw-regular;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: opacity 0.3s;

  &:hover {
    opacity: 0.85;
  }
}
</style>
