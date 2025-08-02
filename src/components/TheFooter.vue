<template>
  <footer class="footer">
    <div class="footer-row">
      <div class="footer-col address-col">
        <div class="title">Amadeus IT Group</div>
        <div>
          C. Salvador de Madariaga, 1<br>
          28027 Madrid<br>
          Spain
        </div>
      </div>
      <div class="footer-col social-col">
        <span class="follow-label">Follow us on</span>
        <a href="#" aria-label="Twitter"><img src="../assets/Twitter.svg" alt="Twitter"></a>
        <a href="#" aria-label="YouTube"><img src="../assets/Youtube.svg" alt="YouTube"></a>
      </div>
    </div>

    <div class="footer-row footer-bottom">
      <div class="footer-col copyright-col">
        Copyright © {{ year }} Amadeus Hotels. All rights reserved.
      </div>
      <div class="footer-col credit-col">
        Photos by Felix Mooneeram &amp; Serge Kutuzov on Unsplash
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear();
</script>

<style scoped lang="scss">
@import "@/styles/variables";

.footer {
  background: #16191f;
  color: #fafbfc;
  box-sizing: border-box;
  width: 100%;
  font-family: inherit;
  padding: 38px 6vw 12px 6vw;

  .footer-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 48px;
    width: 100%;
    margin: 0 auto;

    .footer-col {
      flex: 1 1 0;
      min-width: 140px;
      font-size: 1.05rem;
      &.address-col {
        .title {
          font-weight: 700;
          font-size: 1.12rem;
          letter-spacing: 1px;
          margin-bottom: 7px;
        }
        div {
          color: #dcdcdc;
          font-size: 1rem;
          line-height: 1.5;
        }
      }
      &.social-col {
        display: flex;
        align-items: center;
        justify-content: flex-end;
        gap: 13px;
        .follow-label {
          color: #cccccc;
          font-size: 1rem;
          margin-right: 7px;
        }
        img {
          width: 32px;
          height: 32px;
          filter: brightness(2.1);
          transition: filter 0.18s;
        }
        a:hover img {
          filter: brightness(2.8) drop-shadow(0 0 3px #fd0);
        }
      }
      &.copyright-col {
        color: #fafbfc;
        font-size: 1.01rem;
        text-align: left;
      }
      &.credit-col {
        color: #aaa;
        font-size: 0.97rem;
        text-align: right;
      }
    }
  }

  .footer-bottom {
    margin-top: 12px;
    border-top: 1px solid #23242a;
    padding-top: 12px;
  }
}


@media (max-width: 900px) and (min-width: 769px) {
  .footer-row {
    &:first-child {
      flex-direction: row;
      justify-content: space-between;
      align-items: center;
      gap: 48px;

      .footer-col {
        flex: 1 1 0;
        min-width: 140px;

        &.address-col {
          text-align: left;
        }

        &.social-col {
          justify-content: flex-end;
        }
      }
    }

    &.footer-bottom {
      flex-direction: column;
      align-items: center;
      gap: 8px;
      text-align: center;

      .footer-col {
        width: 100%;
        text-align: center !important;

        &.copyright-col {
          text-align: center !important;
        }

        &.credit-col {
          text-align: center !important;
        }
      }
    }
  }
}


@media (max-width: 768px) {
  .footer-row {
    flex-direction: column;
    align-items: center;
    gap: 15px;
    text-align: center;

    .footer-col {
      width: 100%;
      text-align: center !important;
      justify-content: center !important;
      margin-bottom: 8px;

      &.address-col {
        text-align: center !important;

        .title {
          text-align: center;
        }

        div {
          text-align: center;
        }
      }

      &.social-col {
        justify-content: center !important;
        text-align: center !important;

        .follow-label {
          text-align: center;
        }
      }

      &.copyright-col {
        text-align: center !important;
      }

      &.credit-col {
        text-align: center !important;
      }
    }

    &.footer-bottom {
      border-top: 1px solid #23242a;
      padding-top: 15px;
      margin-top: 20px;
      gap: 12px;
    }
  }
}

@media (max-width: 600px) {
  .footer {
    padding: 20px 3vw;
    font-size: .98rem;
  }
}
</style>
