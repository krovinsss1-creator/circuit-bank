<template>
  <footer class="footer">
    <!-- Decorative large "C" -->
    <div class="footer__deco-c">C</div>

    <div class="footer__inner">
      <!-- Links grid -->
      <div class="footer__links">
        <div class="footer__col">
          <h4 class="footer__col-title">Help</h4>
          <ul class="footer__col-list">
            <li><a href="#">Contact us</a></li>
            <li><a href="#">Help centre</a></li>
            <li><a href="#">System status</a></li>
            <li><a href="#">Developers API</a></li>
            <li><a href="#">Site Map</a></li>
          </ul>
        </div>

        <div class="footer__col">
          <h4 class="footer__col-title">Security & Protection</h4>
          <ul class="footer__col-list">
            <li><a href="#">How We Protect Your Money</a></li>
            <li><a href="#">Learn About Scams</a></li>
            <li><a href="#">Report Lost Device</a></li>
            <li><a href="#">Security Bugs</a></li>
            <li><a href="#">Consumer Security<br />Insight Report</a></li>
          </ul>
          <div class="footer__col-sub">
            <h4 class="footer__col-title">Investments</h4>
            <ul class="footer__col-list">
              <li><a href="#">Stocks</a></li>
              <li><a href="#">Commodities</a></li>
            </ul>
          </div>
        </div>

        <div class="footer__col">
          <h4 class="footer__col-title">Global Finances</h4>
          <ul class="footer__col-list">
            <li><a href="#">International Transfers</a></li>
            <li><a href="#">eSIM Data Plans</a></li>
            <li><a href="#">Lounges</a></li>
            <li><a href="#">Insurance</a></li>
            <li><a href="#">Donations</a></li>
          </ul>
        </div>

        <div class="footer__col">
          <h4 class="footer__col-title">Accounts</h4>
          <ul class="footer__col-list">
            <li><a href="#">Personal Account</a></li>
            <li><a href="#">Joint Account</a></li>
            <li><a href="#">Professional Account</a></li>
            <li><a href="#">Savings Accounts</a></li>
            <li><a href="#">For ages 16-17</a></li>
            <li><a href="#">Parents and guardians</a></li>
          </ul>
        </div>

        <div class="footer__col">
          <h4 class="footer__col-title">Smart Spending</h4>
          <ul class="footer__col-list">
            <li><a href="#">Cards</a></li>
            <li><a href="#">Send & Receive</a></li>
            <li><a href="#">Circuit Pay</a></li>
            <li><a href="#">Money Management</a></li>
            <li><a href="#">Linked Accounts</a></li>
          </ul>
        </div>
      </div>

      <!-- Brand row -->
      <div class="footer__brand-row">
        <div class="footer__logo">
          <div class="logo-icon">
            <div class="logo-icon__border"></div>
            <span class="logo-icon__letter">C</span>
          </div>
          <span class="footer__brand">The Circuit bank</span>
        </div>
      </div>

      <!-- Divider -->
      <div class="footer__divider"></div>

      <!-- Legal row -->
      <div class="footer__legal">
        <span class="footer__legal-country">The United states of America</span>
        <div class="footer__legal-links">
          <a href="#">Website terms</a>
          <a href="#">Complaints</a>
          <a href="#">Privacy</a>
          <a href="#">Customer Vuherability</a>
        </div>
      </div>

      <!-- Data privacy -->
      <div class="footer__privacy">
        <a href="#">Data Privacy Statement for Candidates</a>
      </div>

      <!-- Legal text -->
      <div class="footer__legal-text">
        <p>© The Circuit Bank Ltd 2025</p>
        <br />
        <p>To find out more about which Circuit Bank entity you receive services from, please check our corresponding <a href="#">FAQ page</a>. If you have any other questions, please reach out to us via the in-app chat in the Circuit Bank app.</p>
        <br />
        <p>Circuit Bank Ltd. is registered in The United States of America (No. 08804411), is authorised by the Financial Conduct Authority to offer e-money and payment services under the Electronic Money Regulations 2011 (FRN: 900562), and is registered with the Financial Conduct Authority to offer cryptocurrency services under the Money Laundering, Terrorist Financing and Transfer of Funds (Information on the Payer) Regulations 2017. Commodities services are provided by Circuit Bank Ltd and are not regulated by the Financial Conduct Authority.</p>
        <p>Circuit Bank Ltd. (No. 10618740) is authorised by the Financial Conduct Authority to undertake insurance distribution activities (FRN: 780586). Our insurance products are arranged by Circuit Bank, an appointed representative of Circuit Bank Ltd.</p>
        <p>Investment services are provided by Circuit Bank Trading Ltd. (No. 11567840), which is authorised and regulated by the Financial Conduct Authority (FRN: 933846).</p>
        <br />
        <p>The registered address of Circuit Bank Ltd. is at 30 South Colonnade, Chicago, The United States of America, E14 5HX. You can read more about our <a href="#">terms and policies here</a>.</p>
      </div>

      <!-- Outline "C" -->
      <div class="footer__outline-c">
        <div class="footer__outline-c-border"></div>
      </div>
    </div>
  </footer>
</template>

<style lang="scss" scoped>
.footer {
  width: 100%;
  min-height: 5600px; // matches the Figma section height
  background: $color-white;
  position: relative;
  overflow: hidden;

  &__deco-c {
    position: absolute;
    font-size: 652.86px;
    font-weight: $fw-light;
    line-height: 0.8;
    color: #EAEAEA;
    top: 0;
    left: 38.86px;
    pointer-events: none;
    user-select: none;
  }

  &__inner {
    position: relative;
    z-index: 2;
    max-width: $content-width;
    margin: 0 auto;
    padding: 80px $content-padding 0;
    display: flex;
    flex-direction: column;
    gap: 105px;
  }

  &__links {
    display: flex;
    gap: 68px;
  }

  &__col {
    display: flex;
    flex-direction: column;
    gap: 28px;

    &-title {
      font-size: $fs-18;
      font-weight: $fw-medium;
      line-height: 1.2;
      color: $color-black;
      margin-bottom: 0;
    }

    &-list {
      display: flex;
      flex-direction: column;
      gap: 28px;

      li a {
        font-size: $fs-18;
        font-weight: $fw-regular;
        line-height: 1.2;
        color: $color-grey;
        transition: color 0.2s;

        &:hover {
          color: $color-black;
        }
      }
    }

    &-sub {
      display: flex;
      flex-direction: column;
      gap: 28px;
      margin-top: 28px;
    }
  }

  &__brand-row {
    display: flex;
    align-items: center;
    gap: 5px;
  }

  &__logo {
    display: flex;
    align-items: center;
    gap: 5px;
  }

  &__brand {
    font-size: $fs-36;
    font-weight: $fw-medium;
    line-height: 0.8;
    color: $color-black;
  }

  &__divider {
    width: 100%;
    height: 1px;
    background: $color-black;
  }

  &__legal {
    display: flex;
    align-items: center;
    gap: 103px;
  }

  &__legal-country {
    font-size: $fs-18;
    font-weight: $fw-regular;
    line-height: 1.2;
    color: $color-grey;
    white-space: nowrap;
  }

  &__legal-links {
    display: flex;
    align-items: center;
    gap: 24px;

    a {
      font-size: $fs-18;
      font-weight: $fw-regular;
      line-height: 1.2;
      color: $color-grey;
      white-space: nowrap;
      transition: color 0.2s;

      &:hover {
        color: $color-black;
      }
    }
  }

  &__privacy {
    a {
      font-size: $fs-18;
      font-weight: $fw-regular;
      line-height: 1.2;
      color: $color-grey;
      transition: color 0.2s;

      &:hover {
        color: $color-black;
      }
    }
  }

  &__legal-text {
    font-size: $fs-18;
    font-weight: $fw-medium;
    line-height: 1.4;
    color: $color-grey;

    a {
      color: $color-grey;
      text-decoration: underline;

      &:hover {
        color: $color-black;
      }
    }

    p {
      margin-bottom: 1em;
    }
  }

  &__outline-c {
    position: relative;
    width: 1195px;
    height: 518px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: center;

    &-border {
      width: 100%;
      height: 100%;
      border: 25.91px solid #EAEAEA;
      border-radius: 116.58px;
    }
  }
}

// Reuse logo-icon from header
.logo-icon {
  position: relative;
  width: 32px;
  height: 29.77px;
  display: flex;
  align-items: center;
  justify-content: center;

  &__border {
    position: absolute;
    width: 29.77px;
    height: 29.77px;
    border: 1.49px solid $color-black;
    border-radius: 6.7px;
    top: 0;
    left: 2.23px;
  }

  &__letter {
    position: relative;
    z-index: 1;
    font-size: 37.5px;
    font-weight: $fw-light;
    line-height: 0.8;
    color: $color-black;
  }
}
</style>
