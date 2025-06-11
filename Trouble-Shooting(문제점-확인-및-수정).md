</div>
</details>

<details>
<summary><h1> 유저 프로그램 실행 시 Kernel Panic 발생 </h1>(2025-06-09)</summary>
<div markdown="1">

## 발생 로그
Kernel panic in run: PANIC at ../../devices/disk.c:425 in select_sector(): assertion `sec_no < d->capacity' failed.


`args-none`, `exit`, `halt` 등 기본 유저 프로그램 실행 시 `select_sector()`에서 잘못된 sector 접근으로 패닉 발생

---

## 발생 이유

- FAT 기반 파일 시스템에서 **루트 디렉토리(root directory)**가 생성되어 있지 않음
- `dir_open_root()` → `inode_open(ROOT_DIR_SECTOR)` 경로에서 디스크에서 유효하지 않은 inode를 읽게 됨
- `ROOT_DIR_SECTOR`에는 쓰레기 값(0xcccccccc 등)이 들어 있었고, 해당 sector로 접근하다 panic 발생

---

## 왜 루트 디렉토리가 필요한가?

> 그냥 아무 위치에 디렉토리를 만들면 안 되는가?

- `dir_open_root()`는 항상 `ROOT_DIR_SECTOR`에서 시작하도록 설계되어 있음
- 루트 디렉토리는 파일 시스템의 시작점이므로 반드시 **고정된 위치에 존재해야 함**
- 다른 위치에 디렉터리를 생성하더라도 루트로서 인식되지 않음 → 사용자 파일 생성/열기 불가능

---

## 해결 방법

### `create_root_dir_inode()` 함수 작성
```c
void create_root_dir_inode(void) {
	cluster_t clst = ROOT_DIR_CLUSTER;
	fat_put(clst, EOChain);

	uint8_t *zero_buf = calloc(1, DISK_SECTOR_SIZE);
	if (zero_buf == NULL) PANIC("create_root_dir_inode: OOM");
	disk_write(filesys_disk, cluster_to_sector(clst), zero_buf);
	free(zero_buf);

	struct inode_disk root_inode;
	ASSERT(sizeof root_inode == DISK_SECTOR_SIZE);
	memset(&root_inode, 0, sizeof root_inode);
	root_inode.start = clst;
	root_inode.length = 0;
	root_inode.magic = INODE_MAGIC;
	root_inode.isdir = true;

	disk_write(filesys_disk, ROOT_DIR_SECTOR, &root_inode);
}
```

### do_format() 내에서 호출 추가
```c
static void do_format(void) {
	fat_create();
	create_root_dir_inode();  // 루트 디렉토리 inode 생성
	fat_close();
}
```


</div>
</details>

<details>
<summary><h1> dir-mk-tree 실패 </h1>(2025-mm-dd)</summary>
<div markdown="1">
로직 상 문제가 없지만 출력이 close /0/2/0/3 이 나와야 하는데, close /0 으로만 나옴

## 발생 이유
parse_path에서 strtok_r을 사용하는데, 원본 문자열에 그대로 사용해서 잘리는 문제 발생

## 해결 방법
parse_path에는 복사한 문자열을 넘겨줌

</div>
</details>

<details>
<summary><h1> 복붙용 </h1>(2025-mm-dd)</summary>
<div markdown="1">

</div>
</details>
