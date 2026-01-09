<h1>CI 도구 비교분석</h1>
<hr>
<p>코드 통합 과정에서 발생하는 <strong>빌드 실패 및 병합 오류를 근본적으로 해결</strong>하기 위해 <strong>'피드백 루프의 속도'를 중요한 전제 조건으로 설정</strong>했습니다. 피드백 루프란 개발자가 코드를 푸시한 시점부터 그 결과를 확인하기까지의 '대기 시간'을 의미하며, 이 시간이 짧을수록 개발자의 작업 맥락(Context)이 온전히 보존되어 오류 수정 비용이 획기적으로 낮아집니다.</p>
<p>나아가 피드백 속도의 향상은 코드 통합 빈도를 높이는 트리거가 되고, 통합 빈도가 높아질수록 한 번에 발생하는 오류의 파급 범위와 크기는 작아져 해결 난이도가 낮아지는 선순환을 만듭니다. 특히 Spring Boot처럼 빌드 부하가 큰 환경에서는 이 루프를 5~10분 이내로 단축하는 것이 의존성 충돌과 기능 병합 오류를 기술적으로 제어하기 위한 필수 전제 조건입니다.</p>
<p><strong>현대의 주요 CI 도구들은 캐싱 기능을 통해 이 속도 조건을 충족</strong>할 수 있으므로(CI 도구 자체가 속도에 미치는 영향은 제한적), 실제 도구 선정의 핵심 기준은 다음과 같습니다.</p>
<p><strong>1순위: 플랫폼 연동</strong> - 사용 중인 플랫폼과의 네이티브 통합 여부
<strong>2순위: 설정 편의성</strong> - 빠른 구축과 낮은 유지보수 부담</p>
<p>해당 순위를 고려한 이유는 플랫폼 연동과 설정 편의성이 피드백 루프의 속도와 가장 연관이 있다고 판단했기 때문입니다.</p>
<h2>평가 기준 정의</h2>
<p><strong>플랫폼 연동</strong></p>

등급 | 정의
-- | --
(상) | 네이티브 통합, 파일 추가만으로 동작
(중) | 별도 서비스 가입 후 OAuth 연동 (클릭 몇 번)
(하) | 웹훅 + 플러그인 수동 설정, 또는 미러링/사용 불가


<hr>
<h3>6. Artifact 단계</h3>
<pre><code class="language-yaml">      - name: Upload Test Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test/
          retention-days: 

      - name: Upload Coverage Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: build/reports/jacoco/test/html/
          retention-days: 

      - name: Upload Checkstyle Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: checkstyle-report
          path: build/reports/checkstyle/
          retention-days: 30

</code></pre>
<h2>Backend SpringBoog CI</h2>
<pre><code class="language-yaml">name: BE PR CI Pipeline

on:
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17 (with Gradle cache)
        uses: actions/setup-java@v4
        with:
          java-version: &quot;17&quot;
          distribution: &quot;temurin&quot;
          cache: gradle

      - name: Lint &amp; static analysis
        run: ./gradlew checkstyleMain checkstyleTest --no-daemon

      - name: Package
        run: ./gradlew bootJar --no-daemon

      - name: Static analysis (SpotBugs)
        run: ./gradlew spotbugsMain spotbugsTest --no-daemon

      - name: Run tests
        run: ./gradlew test --no-daemon

      - name: Verify coverage
        run: ./gradlew jacocoTestCoverageVerification --no-daemon

      - name: Upload test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: build/reports/tests/test/
          retention-days: 14

      - name: Upload coverage reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report-${{ github.sha }}
          path: build/reports/jacoco/
          retention-days: 14

      - name: Upload build artifact (jar)
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: app-jar-${{ github.sha }}
          path: build/libs/*.jar
          retention-days: 14

      - name: Upload build artifact (jar) - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: artifact-jar-latest
          path: build/libs/*.jar
          retention-days: 14
</code></pre>
<h2>Frontend CI Dev</h2>
<pre><code class="language-yaml">name: FE DEV PR CI Pipeline

on:
  pull_request:
    branches: [develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: &quot;20&quot;
          cache: &quot;npm&quot;

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint --if-present

      - name: Type check
        run: npm run typecheck --if-present

      - name: Build
        run: npm run build

      - name: Unit tests
        run: npm test --if-present

      - name: Upload lint/test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: |
            coverage/**
            test-results/**
            reports/**
            junit.xml
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.sha }}
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

      - name: Upload build artifact - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-latest
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

</code></pre>
<h2>Frontend CI Main</h2>
<pre><code class="language-yaml">name: FE MAIN PR CI Pipeline

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: &quot;20&quot;
          cache: &quot;npm&quot;

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint --if-present

      - name: Type check
        run: npm run typecheck --if-present

      - name: Build
        run: npm run build

      - name: Unit tests
        run: npm test --if-present

      - name: Install Playwright Browsers
        run: npx playwright install --with-deps chromium

      - name: Start server
        run: |
          npm run start &amp;
          npx wait-on &lt;http://localhost:3000&gt; --timeout 60000
        env:
          NODE_ENV: production

      - name: Run E2E tests
        run: npm run test:e2e --if-present

      - name: Upload lint/test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: |
            coverage/**
            test-results/**
            reports/**
            junit.xml
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.sha }}
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

      - name: Upload build artifact - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-latest
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14
</code></pre>
<h2>AI FastAPI CI</h2>
<pre><code class="language-yaml">name: AI PR CI Pipeline

on:
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: &quot;3.11&quot;
          cache: &quot;pip&quot;

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Lint (ruff)
        run: ruff check .

      - name: Format check (ruff)
        run: ruff format --check .

      - name: Type check (mypy)
        run: mypy . --ignore-missing-imports

      - name: Build artifact (wheel) - sha
        if: success()
        run: |
          python -m pip install build
          python -m build

      - name: Run tests (pytest + coverage)
        run: |
          pytest -q --maxfail=1 --disable-warnings \\
            --junitxml=pytest.xml \\
            --cov=ai-app \\
            --cov-report=term-missing \\
            --cov-report=xml:coverage.xml \\
            --cov-report=html:htmlcov

      - name: Upload reports (tests/coverage)
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ai-ci-reports-${{ github.sha }}
          path: |
            pytest.xml
            htmlcov/**
            coverage.xml
            reports/**
            test-results/**
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact (wheel/sdist) - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: python-dist-${{ github.sha }}
          path: dist/**
          retention-days: 14

      - name: Upload build artifact (wheel/sdist) - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: python-dist-latest
          path: dist/**
          retention-days: 14

</code></pre>
<!-- notionvc: 58fd12dc-caac-4f69-9f3c-d80a5e1de1f4 -->