# Sposób wyświetlania robotów
 
## Problem z PictureBox
 
Intuicyjnym rozwiązaniem było przypisanie każdemu robotowi osobnej kontrolki PictureBox. Podejście odrzuciliśmy z trzech powodów:
 
- Color::Transparent w WinForms nie jest prawdziwą przezroczystością, tło jednej kontrolki przykrywało sąsiedniego robota
- Obrót wymagał tworzenia nowego obiektu Bitmap co klatkę dla każdego robota, setki alokacji pamięci na sekundę

## Zastosowane rozwiązanie: Panel
 
Wszystkie roboty rysowane są na jednym obiekcie Panel w zdarzeniu Paint:
 
```
GraphicsState^ state = g->Save();
g->TranslateTransform(px, py);     // przesuń do pozycji robota
g->RotateTransform(angle);         // obróć układ współrzędnych
g->DrawImage(originalRobotImg, -hw, -hh);
g->Restore(state);
```
 
Oryginalna grafika wczytywana jest raz przy starcie i używana wielokrotnie.
 
## Przezroczystość
 
Grafika zapisana w formacie respektuje kanał alfa podczas DrawImage, więc nakładające się roboty wyświetlają się bez wzajemnego przesłanianiem się tłami.
 