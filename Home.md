procedure TFrmMain.edt_userNameKeyPress(Sender: TObject; var Key: Char);
begin
     If Key = #13 Then Begin
    If HiWord(GetKeyState(VK_SHIFT)) <> 0 then
     SelectNext(Sender as TWinControl,False,True)
    else
     SelectNext(Sender as TWinControl,True,True) ;
     Key := #0
end;
end;