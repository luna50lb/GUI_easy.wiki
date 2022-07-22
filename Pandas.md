# DataFrame

## データフレームのセルの値を変更する
```
df.loc[ df['v0']<0, 'v0' ]=0
df.at[0, 'v0']=2.5
df['a0']=df['a0'].replace(to_replace=[np.nan],value=None)
```


# 時系列
## 日時に日数(整数)を加える
`pd.to_timedelta(np.arange(0,10), unit='D')`を使えます。

## 月曜日を週始めの日として用いる
```
df_x=pd.DataFrame({'date':pd.date_range(start='2021-12-26', end='2022-01-13', freq='D' )})
df_x['day_name']=df_x['date'].dt.day_name()
df_x['plus']=pd.to_timedelta(df_x['date'].dt.dayofweek, unit='D')
df_x['Monday']=df_x['date'] - df_x['plus']
```


