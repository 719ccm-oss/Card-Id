uvicorn app:app --reloadcurl -X POST "http://127.0.0.1:8000/analyze_card/" \
  -H "accept: application/json" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@charizard.jpg"curl "http://127.0.0.1:8000/simulate_multi/?card_label=Charizard%20Base%20Set&min_grade=7&max_grade=10&grading_cost=40"curl "http://127.0.0.1:8000/simulate_multi_report/?card_label=Charizard%20Base%20Set&pdf=true" \
  --output charizard_report.pdfcard_label,quantity,grading_cost
Charizard Base Set,2,40
Mewtwo Holo,3,30
Pikachu Promo,5,25curl -F "file=@portfolio.csv" "http://127.0.0.1:8000/portfolio_report/?pdf=true" \
  --output portfolio_report.pdf
