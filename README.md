# WebMVC MCP Server Sample

Spring AI MCP Server with WebMVC transport (SSE) 샘플 프로젝트입니다.

## 특징

- **Transport**: HTTP/SSE (Server-Sent Events)
- **Deployment**: 독립적인 웹 서비스로 실행
- **Multi-client**: 여러 클라이언트가 동시 접속 가능
- **Remote Access**: 네트워크를 통한 원격 접속 지원

## 제공하는 Tools

### 1. getTouristWeatherIndex
- **설명**: 도시 코드로 현재 날짜의 관광지 TCI(기후 쾌적도) 지수를 조회합니다
- **파라미터**:
  - `cityAreaId`: 도시 코드 (예: 1168000000은 서울 강남구)
- **구현**: `WeatherService.java`

### 2. getTouristWeatherByDate
- **설명**: 도시 코드와 특정 날짜로 관광지 TCI 지수를 조회합니다
- **파라미터**:
  - `cityAreaId`: 도시 코드
  - `date`: 조회할 날짜 (형식: yyyyMMdd, 예: 20251103)
- **구현**: `WeatherService.java`

### 3. getCityInfo
- **설명**: 주요 도시 코드 정보를 반환합니다
- **파라미터**: 없음
- **구현**: `WeatherService.java`

### 4. getCurrentDateTimeWithZone
- **설명**: 특정 타임존의 현재 날짜와 시간을 조회합니다
- **파라미터**:
  - `zoneId`: Zone ID (예: Asia/Seoul, America/New_York, Europe/London)
- **구현**: `DateTimeService.java`

## 프로젝트 구조

```
my-webmvc-mcp/
├── pom.xml                                    # Maven 설정 (webmvc, swagger 포함)
├── README.md
└── src/main/
    ├── java/com/example/webmvc/
    │   ├── WebmvcMcpApplication.java          # Main Application
    │   ├── config/
    │   │   ├── McpConfig.java                 # MCP Tool 등록
    │   │   └── SwaggerConfig.java             # Swagger 설정
    │   └── service/
    │       ├── WeatherService.java            # 관광지 날씨 TCI 조회 Tool
    │       └── DateTimeService.java           # 현재 시간 조회 Tool
    └── resources/
        └── application.properties             # 애플리케이션 설정
```

## 빌드 및 실행

### 1. 빌드
```bash
cd C:\workspace-test\my-webmvc-mcp
mvn clean package
```

### 2. 실행
```bash
java -jar target/webmvc-mcp-0.0.1-SNAPSHOT.jar
```

서버가 시작되면 다음 포트에서 실행됩니다:
- **Application**: http://localhost:9090
- **MCP SSE Endpoint**: http://localhost:9090/mcp/sse
- **Swagger UI**: http://localhost:9090/swagger-ui.html
- **API Docs**: http://localhost:9090/api-docs

## MCP 클라이언트 연결 설정

### Claude Desktop 설정 예시

`claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "webmvc-weather-api": {
      "url": "http://localhost:9090/mcp/sse",
      "transport": "sse"
    }
  }
}
```

### 원격 서버 연결 예시
서버를 다른 PC에서 실행한 경우:
```json
{
  "mcpServers": {
    "webmvc-weather-api": {
      "url": "http://remote-server-ip:9090/mcp/sse",
      "transport": "sse"
    }
  }
}
```

## STDIO 방식과의 차이점

| 항목 | STDIO 방식 | WebMVC 방식 (이 프로젝트) |
|------|-----------|--------------------------|
| **Dependency** | `spring-ai-starter-mcp-server` | `spring-ai-starter-mcp-server-webmvc` |
| **Transport** | stdin/stdout | HTTP/SSE |
| **프로세스** | 클라이언트가 직접 시작 | 독립 실행 웹 서버 |
| **접속 범위** | 로컬 PC만 | 네트워크로 원격 접속 가능 |
| **동시 접속** | 단일 클라이언트 | 다중 클라이언트 |
| **배포 방식** | 각 PC에 jar 파일 배포 | 서버 1대만 실행 |

## API 문서 확인

서버 실행 후 브라우저에서 다음 URL로 접속:
- Swagger UI: http://localhost:9090/swagger-ui.html

여기서 MCP 서버가 제공하는 엔드포인트와 스키마를 확인할 수 있습니다.

## 테스트

### MCP Tools 목록 확인
서버 시작 후 로그에서 등록된 Tool 목록을 확인할 수 있습니다:
```
DEBUG com.example.webmvc - Registered MCP Tools:
  - getTouristWeatherIndex
  - getTouristWeatherByDate
  - getCityInfo
  - getCurrentDateTimeWithZone
```

### 클라이언트 테스트
Claude Desktop이나 다른 MCP 클라이언트에서:
1. "서울 강남구 관광지 날씨 알려줘" → `getCityInfo` + `getTouristWeatherIndex` Tool 호출
2. "제주도 관광지 TCI 지수는?" → `getCityInfo` + `getTouristWeatherIndex` Tool 호출
3. "서울 시간대의 현재 시간은?" → `getCurrentDateTimeWithZone` Tool 호출

## 주의사항

- `weather.api.key`는 공공데이터포털(기상청 관광지 기후 지수)의 실제 API 키로 교체하세요
- 프로덕션 환경에서는 보안 설정 (HTTPS, 인증 등)을 추가하세요
- 방화벽 설정에서 9090 포트를 열어야 원격 접속이 가능합니다
