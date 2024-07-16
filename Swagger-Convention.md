### 예시 코드

```java
@Tag(name = "다이어리 컨트롤러", description = "Diary Controller")
@RestController
public class DiaryController {
    private final DiaryService diaryService;

    @Autowired
    public DiaryController(DiaryService diaryService) {
        this.diaryService = diaryService;
    }

    @Operation(summary = "다이어리 생성", description = "일기 텍스트와 날씨를 이용해서 DB에 일기 저장")
    @PostMapping("/create/diary")
    void createDiary(@RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate date, @RequestBody String text) {
        diaryService.createDiary(date, text);
    }

    // 단일 날짜 조회
    @Operation(summary = "단일 날짜 조회", description = "선택한 날짜의 모든 일기 데이터를 가져옵니다.")
    @GetMapping("/read/diary")
    List<Diary> readDiary(@RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate date) {
//        if (date.isAfter(LocalDate.ofYearDay(2024, 1))) {
//            throw new InvalidDate();
//        }
        return diaryService.readDiary(date);
    }

    // 범위 날짜 조회
    @Operation(summary = "범위 날짜 조회", description = "선택한 기간의 모든 일기 데이터를 가져옵니다.")
    @GetMapping("/read/diaries")
    List<Diary> readDiaries(@RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE)@Parameter(name = "조회할 기간의 첫 번째 날", example = "yyyy-MM-dd") LocalDate startDate,
                            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE)@Parameter(name = "조회할 기간의 마지막 날", example = "2023-04-01") LocalDate endDate) {
        return diaryService.readDiaries(startDate, endDate);
    }

```