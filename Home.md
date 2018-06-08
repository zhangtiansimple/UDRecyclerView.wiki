Welcome to the UDRecyclerView wiki!

可下载module直接依赖使用，只需实现列表的Activity继承BaseListActivity，Adpter继承BaseListAdapter，对通用的逻辑进行了封装，只需实现Adapter里的bindData（）方法即可，提高开发效率。

使用步骤：
1.Activity

`public class RecyclerViewTestActivity extends BaseListActivity<Adapter, FileBean> {

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        mList = new ArrayList<>();
        mAdapter = new Adapter(mList, mContext);

        getRecyclerView().setAdapter(mAdapter);
    }

    @Override
    protected SwipeRefreshLayout getSwipeRefreshLayout() {
        return (SwipeRefreshLayout) findViewById(R.id.swiperefreshlayout);
    }

    @Override
    protected RecyclerView getRecyclerView() {
        return (RecyclerView) findViewById(R.id.recycler_view);
    }

    @Override
    protected void requestData(int p, int count) {
    //此处分页请求网络数据 p为第几页 count为多少条
        if (true) {
            new Handler().postDelayed(new Runnable() {
                @Override
                public void run() {
                    mSwipeRefreshLayout.setRefreshing(false);

                    List<FileBean> list = new ArrayList<>();

                    if (list.size() > 0) {
                        mAdapter.updateList(list, true);
                    } else {
                        mAdapter.updateList(null, false);
                    }
                }
            }, 1000);

        } else {
            mSwipeRefreshLayout.setRefreshing(false);

        }
    }

    @Override
    protected int getSchemeColor() {
        return R.color.colorPrimary;
    }

    @Override
    protected int getDivideLineColor() {
        return R.color.colorPrimary;
    }

    @Override
    protected int getDivideHeight() {
        return 5;
    }

    @Override
    protected int getContentView() {
        return R.layout.activity_recycler_view_test;
    }

    @Override
    protected void onResume() {
        super.onResume();
        refreshData();
    }
}
`

2.Adapter

`public class Adapter extends BaseListAdapter<FileBean, Adapter.ViewHolder> {

    public Adapter(List<FileBean> mList, Context mContext) {
        this.mList = mList;
        this.mContext = mContext;
    }
    @Override
    public int getItemLayout() {
        return R.layout.item_list;
    }

    @Override
    public ViewHolder getViewHolder(View view) {
        return new ViewHolder(view);
    }

    @Override
    public void bindData(RecyclerView.ViewHolder holder, FileBean data) {
        ((ViewHolder)holder).title.setText(data.getTitle());
        ((ViewHolder)holder).time.setText(data.getTime());
    }

    class ViewHolder extends RecyclerView.ViewHolder {

        private TextView title;
        private TextView time;

        public ViewHolder(View itemView) {
            super(itemView);

            title = (TextView) itemView.findViewById(R.id.title);
            time = (TextView) itemView.findViewById(R.id.time);
        }
    }
}

public class FileBean {

    private String title;
    private String time;

    public FileBean(String title, String time) {
        this.title = title;
        this.time = time;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getTime() {
        return time;
    }

    public void setTime(String time) {
        this.time = time;
    }
}`

item_list.xml
`<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="48dp"
    android:background="@color/colorAccent"
    android:orientation="vertical">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <TextView
            android:id="@+id/title"
            android:layout_centerVertical="true"
            android:layout_marginLeft="15dp"
            android:textColor="@color/colorPrimary"
            android:text="title"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />

        <TextView
            android:id="@+id/time"
            android:layout_centerVertical="true"
            android:layout_alignParentRight="true"
            android:layout_marginRight="15dp"
            android:text="time"
            android:textColor="@color/colorPrimary"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />

    </RelativeLayout>

</LinearLayout>`

activity_recycler_view_test.xml
`<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <android.support.v4.widget.SwipeRefreshLayout
        android:id="@+id/swiperefreshlayout"
        android:layout_width="match_parent"
        android:background="@color/colorAccent"
        android:layout_height="match_parent">

        <android.support.v7.widget.RecyclerView
            android:id="@+id/recycler_view"
            android:background="#ffffff"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />

    </android.support.v4.widget.SwipeRefreshLayout>

</LinearLayout>`
