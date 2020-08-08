## WaskDatabaseManager

### Table
- `replacement_histories`

### Colum
#### `replacement_histories`
- `replacement_histories_id`(INT) : auto update
- `replace_date`(STRING) : YYYY-MM-DD 형태의 교체 날짜 
- `replace_date_month`(INT) : MM에 해당하는 "월" 정보의 정수 값

### Repoitory
- `public List<ReplacementHistoryEntity> getAll()` : 모든 레코드 읽어오기
- `public List<ReplacementHistoryEntity> getAll(int month)` : 입력한 월에 해당하는 레코드 읽어오기
- `public ReplacementHistoryEntity get(String date)` : 입력한 날짜에 해당하는 레코드 읽어오기
- `public void insert(ReplacementHistoryEntity newReplacementHistory)` : 전체 레코드 입력
- `public void insert(String date)` : 날짜만 입력
- `public void delete(ReplacementHistoryEntity deleteReplacementHistory)` : 특정 레코드 삭제
- `public void delete(String date)` : 특정 날짜를 가진 레코드를 삭제
- `public void deleteAll()` : 모든 레코드 삭제
- `public void update(ReplacementHistoryEntity updatedReplacementHistory)` : 특정 레코드 업데이트

### Test
#### code
```
replacementHistoryRepository = new ReplacementHistoryRepository(this);
replacementHistoryRepository.deleteAll();
replacementHistoryRepository.getAll();
replacementHistoryRepository.insert("2020-08-01");
replacementHistoryRepository.insert("2020-08-22");
replacementHistoryRepository.insert("2020-08-14");
replacementHistoryRepository.insert("2020-08-12");
replacementHistoryRepository.getAll();
replacementHistoryRepository.deleteAll();
replacementHistoryRepository.insert("2020-08-14");
replacementHistoryRepository.insert("2020-08-12");
replacementHistoryRepository.delete("2020-08-12");
ReplacementHistoryEntity history = replacementHistoryRepository.get("2020-08-14");
history.setMonthOfReplaceDate(9);
replacementHistoryRepository.update(history);
replacementHistoryRepository.getAll();
```
#### result
<img src="https://user-images.githubusercontent.com/57310034/89708738-9b3c9180-d9b4-11ea-8459-71df27d307c9.png"/>