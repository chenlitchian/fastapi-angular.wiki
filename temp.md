```
@app.post("/reports/", response_model=Report)
async def create_report(report: Report):
    reports.append(report)
    return report

@app.get("/reports/", response_model=List[Report])
async def get_reports(skip: int = 0, limit: int = 10):
    return reports[skip : skip + limit]

@app.get("/reports/{report_id}", response_model=Report)
async def get_report(report_id: int):
    if report_id < 0 or report_id >= len(reports):
        raise HTTPException(status_code=404, detail="Report not found")
    return reports[report_id]

@app.put("/reports/{report_id}", response_model=Report)
async def update_report(report_id: int, report: Report):
    if report_id < 0 or report_id >= len(reports):
        raise HTTPException(status_code=404, detail="Report not found")
    reports[report_id] = report
    return report

@app.delete("/reports/{report_id}", response_model=Report)
async def delete_report(report_id: int):
    if report_id < 0 or report_id >= len(reports):
        raise HTTPException(status_code=404, detail="Report not found")
    deleted_report = reports.pop(report_id)
    return deleted_report
```

```
class Report(BaseModel):
    name: str
    date: str
    status: str
    created_by: str
```